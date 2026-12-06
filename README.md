# Hi there 👋, I'm Kushal Garg

### Backend Engineer | Distributed Systems · Microservices · Kafka · C++ · PostgreSQL

I'm a Software Development Engineer at **Vehant Technologies**. I build and own production distributed systems and event-driven microservices, written in **C++17** on **Apache Kafka** and **PostgreSQL**. One of them is a transaction scheduler used for airport security screening across multiple Indian airports.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kushal-garg-238051234/)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat&logo=vercel&logoColor=white)](https://kushal-portfolio-website.vercel.app/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:kushalg.dev@gmail.com)
![Location](https://img.shields.io/badge/Based_in-Noida%2C_India-555?style=flat)

> [!NOTE]
> **Now:** Owning 4 production services at Vehant · Contributing fixes to [librdkafka](https://github.com/confluentinc/librdkafka), [RocksDB](https://github.com/meta/rocksdb) and [Apache Traffic Server](https://github.com/apache/trafficserver)
>
> **Learning:** Go, for building cloud-native backend services

---

## 🚀 What I Work On

* ⚙️ A distributed transaction scheduler, with edge and central tiers connected over Kafka
* 📨 KafkaSession, the librdkafka messaging layer shared by four services
* 🛡️ Crash recovery and at-least-once delivery
* ⚡ PostgreSQL performance and async pipelines
* 🔧 Legacy platform modernisation (CentOS → Ubuntu, GTKmm 2.4 → 4)
* 📷 Dual-view imaging from two synchronised detector boards

---

## 💼 Experience

**Software Development Engineer @ Vehant Technologies** · Jul 2025 – Present · Noida

* Built and own a production **distributed transaction scheduler** (C++17) with round-robin and priority load balancing over Kafka
* Cut Kafka offset-commit latency from **14 s to 80 ms** under burst load by switching to a health-checked PostgreSQL pool and an async queue
* Sped up a report query from **over 10 s to under 120 ms**
* Made delivery **at-least-once** with a transactional outbox and ID-based deduplication, and added versioned payloads for safe rollouts
* Fixed a **thread-pool starvation deadlock** that hung workstations, plus shutdown races, using GDB, Valgrind and ASan
* Delivered **100+ tracked features and fixes** across 3 products in 6 months; I own **4 production services**

<details>
<summary>Internship and education</summary>

<br>

| Where | Role | Period |
| --- | --- | --- |
| Vehant Technologies, Noida | Software Development Engineer | Jul 2025 – Present |
| Vehant Technologies, Noida | SDE Intern: XML config APIs, XML → PostgreSQL migration, cppcheck fixes across 50+ classes | Jan 2025 – Jun 2025 |
| Jaypee Institute of Information Technology, Noida | B.Tech, Computer Science and Engineering (CGPA 8.5/10) | 2021 – 2025 |

</details>

---

## 🔭 Featured Work

| Project | What it is | Status |
| --- | --- | --- |
| [Outpost](https://github.com/kush300304/Outpost) | A fault-tolerant, CDN-style edge/origin system. Four C++17 services built on hand-written consistent hashing, an LRU cache, a token bucket, a circuit breaker and a write-ahead log. Chaos tests lost **0 of 2,834** acknowledged writes, WAL group commit cut write p50 **14×**, and **160+ tests** run clean under ASan, UBSan and TSan | 🟢 Complete |
| [AgriLink](https://github.com/kush300304/AgriLink) | A farmer-to-buyer marketplace in Node.js, Express and MongoDB. It shows each buyer a fair-price estimate built from the crop's minimum support price plus distance-based logistics. JWT cookie auth, a shared service layer, and Jest + Supertest tests on an in-memory MongoDB, run in CI | 🟢 Complete |

---

## 🤝 Open-Source Contributions

| Project | Pull request | Status |
| --- | --- | --- |
| [librdkafka](https://github.com/confluentinc/librdkafka) | [#5701](https://github.com/confluentinc/librdkafka/pull/5701): stop an outdated offset lookup from undoing a consumer `seek()` and silently skipping messages, with a mock-cluster regression test | 🟡 In review |
| [librdkafka](https://github.com/confluentinc/librdkafka) | [#5704](https://github.com/confluentinc/librdkafka/pull/5704): keep refreshing the OIDC token when the error string is empty | 🟡 In review |
| [RocksDB](https://github.com/meta/rocksdb) | [#15892](https://github.com/meta/rocksdb/pull/15892): fix `CreateColumnFamilyWithImport()` leaving the column family behind | 🟡 In review |
| [Apache Traffic Server](https://github.com/apache/trafficserver) | [#14288](https://github.com/apache/trafficserver/pull/14288): make the `TSSystemState` flags atomic | 🟡 In review |

---

## 🛠 Tech Stack

[![Tech stack](https://skillicons.dev/icons?i=kafka,cpp,postgres,docker,linux,py,git,githubactions)](https://skillicons.dev)

| Area | Technologies |
| --- | --- |
| **Languages** | C++17 (STL, multithreading, RAII) · Python · SQL · C |
| **Backend** | Apache Kafka (librdkafka) · Microservices · Event-driven architecture · PostgreSQL · REST APIs · ZooKeeper |
| **Distributed systems** | Load balancing · Consistent hashing · Caching · Rate limiting · Circuit breakers · Write-ahead logging · Idempotency |
| **Tools and testing** | Linux · Docker · CMake · Git · GitHub Actions · GoogleTest · k6 · GDB · Valgrind · Sanitizers |
| **AI-assisted development** | Agentic coding with self-hosted LLMs and MCP servers · LLM-driven code audits |

---

## 🧠 Interests

* Distributed systems and fault tolerance
* Performance engineering and low-latency systems
* Messaging and event streaming
* Storage and database internals
* Chaos and load testing

---

## 🏆 Competitive Programming

* **LeetCode Knight** (top 7%) · **Codeforces Specialist**
* **1,700+** problems solved across platforms
* Amazon ML Summer School 2024 (top 3,000 nationwide)

<p align="left">
  <a href="https://leetcode.com/u/Kushal_Garg/"><img src="https://img.shields.io/badge/LeetCode-Kushal__Garg-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" /></a>
  <a href="https://codeforces.com/profile/kushaldev"><img src="https://img.shields.io/badge/Codeforces-kushaldev-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" /></a>
  <a href="https://codolio.com/profile/owFxetQr"><img src="https://img.shields.io/badge/All_platforms-Codolio-555555?style=for-the-badge" /></a>
</p>

---

<sub>Happy to talk about distributed systems, microservices and Kafka. Reach out on LinkedIn or by email.</sub>
