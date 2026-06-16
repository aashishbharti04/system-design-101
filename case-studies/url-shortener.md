# 🔗 Design a URL Shortener (e.g. bit.ly)

[← Index](../README.md)

## 1. Requirements
**Functional:** given a long URL, return a short one; visiting the short URL redirects to
the original. Optional: custom aliases, expiry, analytics.
**Non-functional:** highly available, low-latency redirects, scalable, short codes unique.

## 2. Scale estimate
Assume 100M new URLs/month and a **100:1 read:write** ratio.
- Writes: 100M / (30 × 86,400) ≈ **~40 writes/sec**.
- Reads: ≈ **~4,000 reads/sec** → it's a **read-heavy** system (cache aggressively).
- Storage: 100M/month × 5 years × ~500 bytes ≈ a few TB → easily sharded.

## 3. API
```
POST /shorten      { longUrl } -> { shortUrl }
GET  /{shortCode}  -> 301 redirect to longUrl
```

## 4. The core: generating the short code
Short code = a few characters in **base62** (`a-zA-Z0-9`). 7 chars of base62 = 62⁷ ≈
**3.5 trillion** combinations — plenty.

Two approaches:
- **Hash the URL** (e.g. MD5) and take the first chars → must handle collisions (retry with
  salt). Same URL maps to same code.
- **Counter + base62 encode** — a global auto-increment ID encoded to base62. No collisions,
  but needs a distributed counter (e.g. a key-range allocator like ZooKeeper/Snowflake, or
  pre-allocated ID ranges per server).

> Strong answer: pre-generate unique IDs via a **Key Generation Service** (hands out unique
> base62 keys in batches) to avoid collision checks on the hot path.

## 5. Data model
A simple key-value store fits perfectly: `shortCode -> longUrl` (plus createdAt, userId,
expiry). NoSQL (e.g. DynamoDB/Cassandra) scales reads/writes easily; the access pattern is a
single-key lookup.

## 6. High-level design
```
Client -> Load Balancer -> App servers -> Cache (Redis) -> Database
                                       \-> Key Generation Service (for writes)
```
- **Reads:** check Redis first (hot URLs); on miss, read DB and populate cache. Redirect with
  301 (cacheable) or 302 (if you want analytics on every hit).
- **Writes:** get a unique key, store mapping, return short URL.

## 7. Bottlenecks & deep dives
- **Read scaling** — cache + read replicas; CDN for the redirect at the edge.
- **Hot keys** — viral links; the cache handles these naturally.
- **Availability** — replicate the DB; the KGS is a SPOF → run redundant instances with
  pre-allocated ranges.
- **Analytics** — push click events to a **message queue** to avoid slowing redirects.

## Trade-offs recap
Counter-based codes are collision-free but need coordination; hashing is stateless but needs
collision handling. 301 is cacheable (faster) but loses per-click analytics.
