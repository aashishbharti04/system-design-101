# 🐦 Design a Twitter / News Feed

[← Index](../README.md)

## 1. Requirements
**Functional:** post a tweet; follow users; see a home timeline of tweets from people you
follow, newest first.
**Non-functional:** very read-heavy, low-latency timeline loads, highly available, scale to
hundreds of millions of users.

## 2. Scale estimate
- Say 200M daily users, average 2 tweets/day → **~400M tweets/day ≈ ~4,600 writes/sec**.
- Timeline reads dwarf writes (people scroll far more than they post) → **read-heavy**.
- A celebrity may have 100M followers — this is the crux of the design.

## 3. API
```
POST /tweet            { text } -> tweetId
GET  /feed?cursor=...  -> list of tweets (paginated)
POST /follow           { userId }
```

## 4. The core decision: fan-out on write vs read
**Fan-out on write (push)** — when a user tweets, push the tweet id into the precomputed
timeline (a cache list, e.g. Redis) of **every follower**.
- ✅ Timeline reads are instant (just read your list).
- ❌ A celebrity tweet means millions of writes ("fan-out storm").

**Fan-out on read (pull)** — store tweets per author; build the timeline at read time by
merging the latest tweets from everyone you follow.
- ✅ Cheap writes.
- ❌ Expensive, slow reads (merge many authors every load).

## 5. The hybrid (real-world answer)
- Use **fan-out on write** for normal users (fast reads for the common case).
- Use **fan-out on read** for **celebrities** (don't fan out to 100M followers).
- At read time, merge a user's precomputed timeline with the latest tweets from the few
  celebrities they follow. Best of both — this is the **celebrity problem** solution.

## 6. High-level design
```
Post:  Client -> LB -> Tweet Service -> DB (tweets)
                                    \-> Fan-out Service -> Timeline Cache (Redis) [push]
Read:  Client -> LB -> Timeline Service -> Timeline Cache (+ merge celebrity tweets)
```
- **Storage:** tweets in a scalable store (e.g. Cassandra), sharded by tweet/user id.
- **Timeline cache:** Redis lists of tweet ids per user; hydrate tweet content on read.
- **Fan-out:** done asynchronously via a **message queue** so posting stays fast.

## 7. Bottlenecks & deep dives
- **Hot/celebrity users** — handled by the hybrid above.
- **Read scaling** — cache timelines; CDN for media.
- **Ranking** — chronological is simplest; ML-ranked feeds add a scoring service.
- **Consistency** — eventual is fine; a slightly delayed tweet in a feed is acceptable.

## Trade-offs recap
Push optimizes reads at the cost of write amplification; pull does the reverse. The hybrid
picks per-user based on follower count — the key insight interviewers look for.
