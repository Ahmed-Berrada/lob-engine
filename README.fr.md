# LOB Engine — Limit Order Book Matching Engine

[![CI](https://github.com/Ahmed-Berrada/lob-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Ahmed-Berrada/lob-engine/actions/workflows/ci.yml)

*[English version](README.md)*

> **Ce dépôt est le prototype C++ d'[Order_Book](https://github.com/Ahmed-Berrada/Order_Book).** Je l'ai écrit d'abord
> pour comprendre ce qui rend un moteur d'appariement rapide. Le projet continue dans Order_Book (Java 21), qui ajoute
> un journal d'écriture anticipée et la reprise après crash, des passerelles FIX 4.4 et REST, des flux de données de
> marché et d'autres types d'ordres. Ce dépôt est archivé et sert de référence pour les mesures de latence ci-dessous.
> Présentation : [ahmedberrada.com/fr/work/order-book](https://www.ahmedberrada.com/fr/work/order-book).

> Moteur d'appariement haute performance en C++17 — Price-Time Priority FIFO
> **Latence médiane de 149 ns | 5,3 M ops/s sur un i7-10510U (reproduit, voir [Performance](#performance)) | O(log n) matching**

---

## Qu'est-ce qu'un Matching Engine ?

Un **moteur d'appariement** est le composant central de toute bourse ou marché électronique. Son rôle : mettre en correspondance un acheteur et un vendeur qui s'accordent sur un prix, puis générer une transaction.

### Le problème fondamental

Sur un marché, des milliers de participants émettent simultanément des ordres d'achat et de vente. Sans système déterministe :
- Qui est servi en premier quand deux acheteurs veulent le même prix ?
- Comment exécuter un ordre de 200 actions quand un seul vendeur n'en propose que 50 ?
- Comment garantir l'équité entre un institutionnel et un particulier ?

### Pourquoi c'est impératif

| Sans matching engine | Avec matching engine |
|---------------------|---------------------|
| Négociation bilatérale (téléphone) | Exécution en <1μs |
| Opacité sur le prix | Transparence (carnet visible) |
| Risque de contrepartie | Exécution garantie |
| Fragmentation de la liquidité | Centralisation |
| Favoritisme possible | Règles FIFO impartiales |

### Les 3 fonctions essentielles

1. **Découverte du prix (Price Discovery)** — Le prix juste émerge du point de rencontre offre/demande, matérialisé en temps réel dans le carnet d'ordres.

2. **Équité et déterminisme (Fairness)** — Règle Price-Time Priority : le meilleur prix gagne toujours, à prix égal le premier arrivé est servi (FIFO).

3. **Liquidité et efficience** — Centralisation des ordres → spread serré → exécution immédiate → attire plus de participants → cercle vertueux.

### Représentation du carnet d'ordres

```
           ASKS (vendeurs)
           152€  ████  300 actions
           151€  ██    100 actions
           150€  █      50 actions     ← Best Ask
    spread ─────────────────────────
           149€  ███   200 actions     ← Best Bid
           148€  █████ 500 actions
           147€  ██    150 actions
           BIDS (acheteurs)
```

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     MatchingEngine                        │
│                                                          │
│   ┌─────────────────────────────────────────────────┐   │
│   │                  OrderBook                       │   │
│   │                                                  │   │
│   │   Bids: std::map<Price, Level, std::greater>     │   │  ← prix décroissant
│   │   Asks: std::map<Price, Level, std::less>        │   │  ← prix croissant
│   │                                                  │   │
│   │   orders_: unordered_map<ID, Order*>             │   │  ← cancel O(1)
│   │   pool_: PoolAllocator<Order, 65536>             │   │  ← arena alloc
│   │                                                  │   │
│   │   Level = intrusive doubly-linked list (FIFO)    │   │
│   └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

---

## Structure du projet

```
lob-engine/
├── CMakeLists.txt                 # Build system (C++17, -O3 -march=native)
├── README.md                      # English
├── README.fr.md                   # Français
├── include/lob/
│   ├── types.h                    # Price, OrderId, Side, Trade, OrderType
│   ├── order.h                    # Order struct (noeud intrusive list)
│   ├── level.h                    # Price Level (FIFO doubly-linked list)
│   ├── pool_allocator.h           # Arena allocator — blocs de 64K
│   ├── order_book.h               # Carnet d'ordres (maps + hashmap)
│   └── matching_engine.h          # Interface publique
├── src/
│   ├── order_book.cpp             # Logique de matching price-time FIFO
│   └── matching_engine.cpp        # Wrapper (extensible multi-symbole)
├── tests/
│   └── test_orderbook.cpp         # 8 tests unitaires
└── bench/
    └── benchmark.cpp              # 5M ops après un warm-up (latence + throughput)
```

---

## Choix de conception

### 1. Prix en entiers (`int64_t`) — pas de `double`

```cpp
using Price = int64_t;  // 1 tick = 0.01€ → 150.25€ = 15025
```

**Pourquoi :**
- `0.1 + 0.2 ≠ 0.3` en floating-point → bugs de matching
- Comparaison d'entiers = 1 cycle CPU
- En finance, les prix sont discrets (pas de cotation) — c'est naturellement un entier

### 2. `std::map` (Red-Black Tree) pour l'arbre de prix

**Pourquoi pas `unordered_map` :** On a besoin de l'**ordre trié** des prix. `begin()` donne le meilleur prix en O(1). Avec un hash map il faudrait un scan O(n).

**Pourquoi pas un tableau :** Le range de prix est potentiellement grand et sparse. Un tableau indexé par prix gaspillerait de la mémoire.

**Alternative considérée — `boost::flat_map` :** Meilleure localité cache mais O(n) pour l'insertion (shift). Viable si peu de niveaux.

### 3. Liste doublement chaînée intrusive pour les ordres par niveau

```cpp
struct Order {
    // ... données ...
    Order* prev = nullptr;  // pointeurs intrusifs
    Order* next = nullptr;
};
```

**Pourquoi pas `std::list` :** `std::list` alloue un nœud séparé par élément via `malloc`. Avec une liste intrusive, les pointeurs vivent dans la struct Order elle-même → une seule allocation, meilleure localité cache.

**Avantage FIFO :** Push en tail O(1), pop du head O(1), cancel en O(1) depuis n'importe où.

### 4. Pool Allocator (Arena)

```cpp
PoolAllocator<Order, 65536>  // blocs de 64K ordres pré-alloués
```

**Pourquoi :**
- `new`/`delete` → appel système potentiel, 50-200ns de latence non-déterministe
- Le pool pré-alloue et maintient une free-list → alloc/dealloc en ~5ns
- Pas de fragmentation mémoire
- Pas de `malloc` par ordre ; le `std::vector<Trade>` renvoyé par le matching reste alloué sur le tas, donc le chemin critique n'est pas totalement sans allocation

### 5. `unordered_map<OrderId, Order*>` pour le cancel

Permet de retrouver n'importe quel ordre par ID en O(1) amorti, puis de l'unlink de sa liste en O(1). Cancel total = O(1).

### 6. Single-threaded par carnet

**Pourquoi pas de multi-threading :**
- Un carnet est **séquentiel par nature** — l'ordre d'arrivée détermine la priorité
- Les locks détruisent la latence P99
- Un thread par symbole est le pattern standard (LMAX Disruptor, Nasdaq ITCH)

---

## Algorithme de matching

```cpp
// Incoming BID arrive à prix P pour quantité Q
while (Q > 0 && !asks.empty()) {
    Level& best_ask = asks.begin();      // meilleur ask (prix le plus bas)
    
    if (P < best_ask.price) break;       // pas de croisement → stop
    
    Order* resting = best_ask.head;      // FIFO: plus ancien en premier
    uint32_t fill = min(Q, resting->qty);
    
    emit_trade(buyer, seller, best_ask.price, fill);  // trade au prix resting
    
    Q -= fill;
    resting->qty -= fill;
    
    if (resting->qty == 0) remove(resting);  // fully filled
}
if (Q > 0) insert_in_book(order);  // résidu → resting order
```

**Points clés :**
- Le trade se fait au **prix de l'ordre resting** (celui qui était déjà dans le book)
- Le fill est le minimum des deux quantités (partial fill)
- Si l'incoming est entièrement rempli, il ne rentre jamais dans le book

---

## Complexité

| Opération | Complexité | Explication |
|-----------|-----------|-------------|
| Add (pas de match) | O(log n) | Insertion dans le map |
| Add (match même level) | O(1) | `begin()` + head de la liste |
| Add (sweep K levels) | O(K + log n) | K fills + suppression de levels vides |
| Cancel | O(1) | Hashmap lookup + unlink |
| Best bid/ask | O(1) | `begin()` du map |

Avec $n$ = nombre de niveaux de prix actifs (typiquement <1000 sur un instrument liquide).

---

## Performance

`bench/benchmark.cpp` : 5 millions d'opérations après un warm-up de 100 000, seed déterministe (42). Répartition : 60 %
d'ajouts, 25 % d'annulations, 15 % d'ordres agressifs. Chaque opération est chronométrée seule avec
`std::chrono::high_resolution_clock` ; la zone chronométrée inclut aussi le tirage aléatoire du prix et de la quantité,
et une zone vide coûte environ 15 ns.

| Mesure | Première publication | Reproduit (médiane de 8 exécutions) |
|---|---|---|
| Débit | 3,46 M ops/s | 5,34 M ops/s |
| Latence moyenne | 253,16 ns | 166 ns |
| Médiane (P50) | 163 ns | 149 ns |
| P99 | 996 ns | 460 ns |
| P99.9 | 5 517 ns | 909 ns |

- **Première publication :** le matériel et le compilateur n'avaient pas été notés ; chiffres indicatifs.
- **Reproduit :** HP ProBook 450 G7, Intel Core i7-10510U, Ubuntu 24.04, g++ 13.3, `-O3 -march=native`, gouverneur
  `powersave`, pas d'épinglage de cœur, charge moyenne d'environ 1,2. Un portable, pas une machine de benchmark réglée.
  D'une exécution à l'autre, la médiane et le P99 varient de moins de 3 %, le P99.9 d'environ 8 %.

**Valeur extrême connue.** Sur 50 millions d'opérations, la latence maximale est d'environ 68 ms, toujours à la même
opération : la `std::unordered_map` des identifiants qui se réorganise (rehash) avec environ 9,4 millions d'entrées.
La construire avec assez de buckets ramène le maximum à environ 1 ms et augmente le débit d'environ un tiers. L'analyse :
[Lire une queue de latence sans se tromper soi-même](https://www.ahmedberrada.com/fr/writing/reading-a-latency-tail).

---

## Build & Run

```bash
# Build en Release (-O3 -march=native)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j

# Tests unitaires
./build/tests

# Benchmark
./build/bench
```

---

## La suite

Ce prototype s'arrête ici. L'essentiel de sa feuille de route a été construit dans
[Order_Book](https://github.com/Ahmed-Berrada/Order_Book) :

- **Types d'ordres :** ordres au marché, IOC, FOK, post-only, cancel-replace, ordres iceberg et stop.
- **Interfaces :** FIX 4.4 (saisie d'ordres et drop copy), une API REST, des flux de données de marché WebSocket et binaires.
- **Fiabilité :** un journal d'écriture anticipée avec CRC, des snapshots, la reprise après crash et le rejeu.

Reste à faire, prévu pour la phase performance d'Order_Book : épinglage CPU, huge pages, chemin critique sans
allocation, files sans verrou entre l'entrée, le moteur et la sortie, et une table d'identifiants dimensionnée à
l'avance (voir la valeur extrême ci-dessus).

---

## Vocabulaire technique

| Anglais | Français |
|---------|----------|
| Limit Order Book | Carnet d'ordres à cours limité |
| Matching Engine | Moteur d'appariement |
| Best Bid / Ask | Meilleure offre / demande |
| Spread | Fourchette (bid-ask) |
| Fill / Partial fill | Exécution / Exécution partielle |
| Price-Time Priority | Priorité prix-temps |
| Resting order | Ordre au repos (dans le carnet) |
| Aggressive order | Ordre agressif (crossing the spread) |
| Tick | Pas de cotation |
| Throughput / Latency | Débit / Latence |

---

## Licence

MIT. Voir [LICENSE](LICENSE).