<div align="center">

# 🏗️ System Design 101

### Beginner-friendly system design for SDE interviews — concepts + worked case studies.

No hand-wavy diagrams you can't explain. Each building block is short, with the
**trade-offs** interviewers actually probe, plus full walk-throughs of classic designs.

<p>
  <img alt="Concepts" src="https://img.shields.io/badge/Concepts-6-00E5FF?style=for-the-badge&labelColor=0D1117">
  <img alt="Case studies" src="https://img.shields.io/badge/Case%20studies-3-FF2E97?style=for-the-badge&labelColor=0D1117">
  <img alt="Links" src="https://img.shields.io/github/actions/workflow/status/aashishbharti04/system-design-101/links.yml?style=for-the-badge&logo=githubactions&logoColor=white&labelColor=0D1117&color=00FFA3&label=links">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-9D4EFF?style=for-the-badge&labelColor=0D1117">
</p>

</div>

---

## 🧱 Building blocks

| Concept | Covers | Notes |
|---------|--------|-------|
| 📈 **Scalability** | vertical vs horizontal, stateless, load estimation | [concepts/scalability.md](concepts/scalability.md) |
| ⚖️ **Load balancing** | algorithms, L4 vs L7, health checks | [concepts/load-balancing.md](concepts/load-balancing.md) |
| ⚡ **Caching** | where to cache, eviction, invalidation, CDN | [concepts/caching.md](concepts/caching.md) |
| 🗄️ **Databases** | SQL vs NoSQL, replication, sharding, indexing | [concepts/databases.md](concepts/databases.md) |
| 🔀 **CAP & consistency** | CAP, consistency models, quorums | [concepts/cap-and-consistency.md](concepts/cap-and-consistency.md) |
| 📬 **Message queues** | async processing, Kafka vs RabbitMQ, back-pressure | [concepts/message-queues.md](concepts/message-queues.md) |

## 📐 Worked case studies

| Design | Key ideas |
|--------|-----------|
| 🔗 [URL Shortener](case-studies/url-shortener.md) | hashing, base62, read-heavy caching |
| 🚦 [Rate Limiter](case-studies/rate-limiter.md) | token bucket, sliding window, distributed counters |
| 🐦 [Twitter Feed](case-studies/twitter-feed.md) | fan-out on write vs read, the celebrity problem |

> Companion to **[dsa-interview-prep](https://github.com/aashishbharti04/dsa-interview-prep)**,
> **[cs-fundamentals-for-interviews](https://github.com/aashishbharti04/cs-fundamentals-for-interviews)**,
> and **[placement-prep-tracker](https://github.com/aashishbharti04/placement-prep-tracker)**.

---

## 🧭 How to approach a system design interview

A repeatable 6-step framework — say these out loud:

1. **Clarify requirements** — functional (what it does) and non-functional (scale,
   latency, availability). Ask before you assume.
2. **Estimate scale** — users, QPS (reads vs writes), data size/day, bandwidth. Back-of-the
   envelope, not exact.
3. **Define the API** — the key endpoints (e.g. `POST /shorten`, `GET /{code}`).
4. **High-level design** — boxes and arrows: clients → load balancer → services →
   cache → database. Get the happy path working first.
5. **Deep dive** — pick the 1–2 hardest parts (the data model, sharding, the hot path)
   and go deep. This is where you score.
6. **Address bottlenecks** — single points of failure, scaling reads/writes, caching,
   replication. Discuss trade-offs explicitly.

> **Golden rule:** there's no single right answer. Interviewers grade your *reasoning and
> trade-offs*, not memorized architectures. Always say *why* you chose something and what
> you gave up.

## 🤝 Contributing

Add a concept, a case study, or sharpen a trade-off — see [CONTRIBUTING.md](CONTRIBUTING.md).
CI checks internal links. Great for a first open-source PR.

## 📄 License

[MIT](LICENSE) © Aashish Bharti

<div align="center">
<sub>⭐ Star it to revise before interviews — and help other students find it.</sub>
</div>
