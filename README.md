# Hi, I'm Kushal 👋

**Backend & distributed systems engineer.** I work with C++17, Apache Kafka, PostgreSQL and Linux.

I build systems that have to keep working when parts of them fail. At Vehant Technologies I own four production services. One of them is a C++17 distributed transaction scheduler used for airport security screening at several Indian airports.

## What I work on

- **Distributed scheduling over Kafka.** Edge schedulers route live transactions to operators with round-robin and priority load balancing, and spill overflow to a central tier. The system has crash recovery, heartbeats and a 13-state transaction lifecycle.
- **Reliable messaging.** I built the librdkafka layer that all four services share. It gives at-least-once delivery with a transactional outbox and deduplication by ID, and uses versioned payloads for safe rollouts.
- **Performance and debugging.** I cut Kafka offset-commit latency from 14 s to 80 ms under burst load. I tracked down a thread-pool starvation deadlock with GDB, Valgrind and ASan.

## Featured project

### [Outpost](https://github.com/kush300304/Outpost): a fault-tolerant edge/origin system in C++17

A CDN-style system of four C++17 services: a router, caching edges, a write API and a KV store. They're built on hand-written consistent hashing, an LRU cache, a token bucket, a circuit breaker and a write-ahead log.

- **0 of 3,448** acknowledged writes lost in chaos tests that kill storage, the write API and an edge mid-replay
- **14× lower write p50** (113.9 → 7.9 ms) with WAL group commit, while every write is still fsync'd
- **Cache-hit p50 from 44 ms to 1 ms** after finding a Nagle's-algorithm stall (`TCP_NODELAY`)
- **160+ tests** run clean under ASan, UBSan and TSan in CI

## Open source

- **[librdkafka](https://github.com/confluentinc/librdkafka/pull/5701)**: a fix for an outdated offset lookup that could undo a consumer `seek()` and silently skip messages *(in review)*

## Toolbox

C++17 (STL, RAII, templates, multithreading) · C · Python · SQL<br>
Apache Kafka (librdkafka) · ZooKeeper · PostgreSQL · Docker · Linux · CMake<br>
GoogleTest · k6 · GDB · Valgrind · sanitizers · GitHub Actions

## Problem solving

LeetCode **Knight** (top 7%) · Codeforces **Specialist** · 1,700+ problems solved

## Find me

[LinkedIn](https://www.linkedin.com/in/kushal-garg-238051234/) · [Portfolio](https://kushal-portfolio-website.vercel.app/) · [LeetCode](https://leetcode.com/u/Kushal_Garg/) · [Codeforces](https://codeforces.com/profile/kushaldev) · kushalg.dev@gmail.com
