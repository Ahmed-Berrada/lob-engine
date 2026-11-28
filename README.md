# LOB Engine: Limit Order Book Matching Engine

[![CI](https://github.com/Ahmed-Berrada/lob-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Ahmed-Berrada/lob-engine/actions/workflows/ci.yml)

*[Version française](README.fr.md)*

> **This is the C++ prototype of [Order_Book](https://github.com/Ahmed-Berrada/Order_Book).** I wrote it first to learn
> what makes a matching engine fast. The project continues in Order_Book (Java 21), which adds a write-ahead journal and
> crash recovery, FIX 4.4 and REST gateways, market-data feeds and more order types. This repository is archived and
> kept as the reference for the latency figures below. Write-up: [ahmedberrada.com/work/order-book](https://www.ahmedberrada.com/work/order-book).

A single-threaded limit order book matching engine in C++17 with **price-time priority (FIFO)**.

**Median latency 149 ns · 5.3 M ops/s on an i7-10510U (reproduced, see [Benchmark](#benchmark)) · O(log n) matching · O(1) cancel**

## What is a matching engine?

A matching engine is the core of any electronic exchange: it pairs buyers and sellers who agree on a price and emits the resulting trades. It has to be deterministic (same input, same trades), fair (best price first, then first come first served) and fast.

## Benchmark

`bench/benchmark.cpp`: 5 million operations after a 100,000-operation warm-up, deterministic seed (42). Mix: 60 % adds,
25 % cancels, 15 % aggressive orders. Each operation is timed on its own with `std::chrono::high_resolution_clock`; the
timed region also includes the random draws for price and quantity, and an empty timed region costs about 15 ns.

| Metric | First published | Reproduced (median of 8 runs) |
|---|---|---|
| Throughput | 3.46 M ops/s | 5.34 M ops/s |
| Mean latency | 253.16 ns | 166 ns |
| Median (P50) | 163 ns | 149 ns |
| P99 | 996 ns | 460 ns |
| P99.9 | 5,517 ns | 909 ns |

- **First published:** the hardware and compiler were not recorded, so treat these as indicative.
- **Reproduced:** HP ProBook 450 G7, Intel Core i7-10510U, Ubuntu 24.04, g++ 13.3, `-O3 -march=native`, `powersave`
  governor, no core pinning, load average about 1.2. A laptop, not a tuned benchmark machine: the numbers say how the
  engine behaves, not how fast it can go. Between runs the median and P99 moved by less than 3 %, the P99.9 by about 8 %.

**Known tail outlier.** With 50 million operations the maximum latency is about 68 ms, always at the same operation: the
id-to-order `std::unordered_map` rehashing about 9.4 million entries at once. Constructing it with enough buckets brings
the maximum down to about 1 ms and raises throughput by about a third. The investigation is written up in
[Reading a latency tail without fooling yourself](https://www.ahmedberrada.com/writing/reading-a-latency-tail).

## Architecture

```
MatchingEngine
└── OrderBook
    ├── Bids: std::map<Price, Level, std::greater>   best bid = begin()
    ├── Asks: std::map<Price, Level, std::less>      best ask = begin()
    ├── orders_: unordered_map<OrderId, Order*>      O(1) cancel lookup
    ├── pool_:   PoolAllocator<Order, 65536>         arena allocation
    └── Level = intrusive doubly-linked list (FIFO)
```

## Design choices

1. **Integer prices (`int64_t`)**: one tick is 0.01 EUR, so 150.25 EUR is stored as 15025. Floating point breaks equality (`0.1 + 0.2 != 0.3`) and prices are discrete anyway.
2. **`std::map` for the price tree**: the sorted order gives the best price at `begin()` in O(1). A hash map would need an O(n) scan, and an array indexed by price wastes memory on a sparse range.
3. **Intrusive linked list per price level**: the `prev` and `next` pointers live inside `Order`, so there is one allocation per order, better cache locality than `std::list`, and O(1) push, pop and unlink.
4. **Pool allocator**: pre-allocated blocks and a free list make order allocation cost a few nanoseconds with no per-order `malloc` and no fragmentation. The match step still returns a heap-allocated `std::vector<Trade>`, so the hot path is not allocation-free (see the open items below).
5. **Hash map for cancel**: finds any order by id in amortised O(1), then unlinks it from its level in O(1).
6. **Single thread per book**: arrival order defines priority, so a book is sequential by nature. Locks would hurt P99, and the usual scaling pattern is one thread per symbol.

## Matching algorithm

An incoming bid at price P and quantity Q walks the asks from the best price upward while P is at or above the best ask. Each fill is `min(Q, resting quantity)` and trades at the **resting order's price**. Fully filled resting orders are removed, and any remainder of the incoming order is inserted in the book.

| Operation | Complexity |
|---|---|
| Add, no match | O(log n) |
| Add, match at the best level | O(1) |
| Add, sweeping K levels | O(K + log n) |
| Cancel | O(1) |
| Best bid / best ask | O(1) |

Here n is the number of active price levels.

## Project structure

```
include/lob/   types.h, order.h, level.h, pool_allocator.h, order_book.h, matching_engine.h
src/           order_book.cpp, matching_engine.cpp
tests/         test_orderbook.cpp   (8 unit tests)
bench/         benchmark.cpp        (5M operations after a warm-up, latency and throughput)
```

## Build and run

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/tests    # unit tests
./build/bench    # benchmark
```

Release builds use `-O3 -march=native`, so benchmark numbers depend on the CPU they were measured on.

## What came next

This prototype stops here. Most of its roadmap was built in [Order_Book](https://github.com/Ahmed-Berrada/Order_Book):

- **Order types:** market orders, IOC, FOK, post-only, cancel-replace, iceberg and stop orders.
- **Interfaces:** FIX 4.4 order entry and drop copy, a REST API, WebSocket and binary market-data feeds.
- **Reliability:** a CRC-framed write-ahead journal, snapshots, crash recovery and replay.

Still open, and planned for Order_Book's performance phase: CPU pinning, huge pages, a zero-allocation hot path,
lock-free queues between input, engine and output, and a pre-sized id map (see the tail outlier above).

## License

MIT. See [LICENSE](LICENSE).
