# 📈 Scalability

[← Index](../README.md)

## What it means
The ability of a system to handle growing load by adding resources — without rewriting it.

## Vertical vs Horizontal scaling
- **Vertical (scale up)** — bigger machine (more CPU/RAM). Simple, but has a ceiling and is
  a single point of failure.
- **Horizontal (scale out)** — more machines behind a load balancer. Near-unlimited, fault
  tolerant, but needs statelessness and adds coordination complexity.

> Interview default: prefer **horizontal** scaling for web tiers; it's how real systems grow.

## Stateless vs Stateful
A **stateless** service keeps no per-client data between requests, so any instance can
serve any request — essential for horizontal scaling. Push state to a shared store
(database, Redis) or the client (tokens). **Stateful** services (e.g. databases) are
harder to scale and need replication/sharding.

## Back-of-the-envelope estimation
Interviewers love quick math. Memorize:
- **1 day ≈ 86,400 s ≈ 10⁵ s.** So *1 million requests/day ≈ 12 requests/sec*.
- Read:write ratios are often **100:1** or higher for social/content apps.
- Storage/day = writes/day × size per record.

**Example:** 10M daily active users, each making 10 reads/day → 100M reads/day ≈ ~1,160
reads/sec average, plan for ~3–5× peak.

## Common scaling techniques
Load balancing · caching · database replication & sharding · CDNs · async processing with
queues · microservices. (Each has its own page in [concepts/](.).)

## Trade-offs to mention
- More nodes → more **complexity** (consistency, deployment, debugging).
- Scaling reads (replicas, cache) is easier than scaling **writes** (sharding).
- Don't scale prematurely — measure first; simplicity is a feature.
