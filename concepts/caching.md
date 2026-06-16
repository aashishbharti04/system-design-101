# ⚡ Caching

[← Index](../README.md)

## Why cache
Store frequently accessed data in fast storage (memory) to cut latency and reduce load on
databases/services. The biggest single lever for read-heavy systems.

## Where you can cache
- **Client / browser** — static assets, via cache headers.
- **CDN** — static + some dynamic content at edge locations near users.
- **Application / in-memory** — local cache in the service process (fast, not shared).
- **Distributed cache** — Redis / Memcached, shared across instances.
- **Database cache** — query/result caching inside the DB.

## Caching strategies (read/write patterns)
- **Cache-aside (lazy loading)** — app checks cache; on miss, reads DB and populates cache.
  Most common. Risk: stale data, thundering herd on cold start.
- **Read-through** — cache library loads from DB on miss automatically.
- **Write-through** — write to cache and DB together. Consistent, slower writes.
- **Write-back (write-behind)** — write to cache, flush to DB later. Fast, risk of data loss.

## Eviction policies
- **LRU** (least recently used) — most common default.
- **LFU** (least frequently used) — keeps popular items.
- **TTL** (time to live) — expire after a fixed time.

## Cache invalidation — the hard part
> "There are only two hard things in CS: cache invalidation and naming things."
- Use **TTLs** so stale data self-heals.
- Invalidate on write (cache-aside delete) to avoid serving old values.
- Beware **thundering herd**: many misses hitting the DB at once → use locks or request
  coalescing.

## Trade-offs
- Caching adds a **consistency** problem (cache vs source of truth).
- Memory is limited and costly — cache the hot set, not everything.
- A cache is an optimization, not a source of truth; the system must work (slower) without it.
