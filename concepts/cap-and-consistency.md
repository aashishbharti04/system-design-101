# 🔀 CAP Theorem & Consistency

[← Index](../README.md)

## CAP theorem
In a distributed system you can guarantee only **two of three** during a network partition:
- **C — Consistency:** every read sees the latest write.
- **A — Availability:** every request gets a (non-error) response.
- **P — Partition tolerance:** the system keeps working despite dropped network messages.

Since network partitions **will** happen, P is mandatory — so the real choice is **C vs A**:
- **CP systems** — sacrifice availability to stay consistent (e.g. HBase, ZooKeeper, traditional RDBMS).
- **AP systems** — stay available, serve possibly stale data (e.g. Cassandra, DynamoDB).

## PACELC (the fuller picture)
If **P**artition → choose **A** or **C**; **E**lse (normal operation) → choose **L**atency
or **C**onsistency. Real systems trade latency for consistency even when healthy.

## Consistency models
- **Strong consistency** — reads always return the latest write. Simple to reason about,
  higher latency.
- **Eventual consistency** — replicas converge over time; reads may be stale briefly. High
  availability and performance (DNS, shopping carts).
- **Causal / read-your-writes** — middle grounds that preserve specific guarantees users notice.

## Quorums (tunable consistency)
With N replicas, require **W** acks on write and **R** on read.
- If **W + R > N**, reads and writes overlap → strong consistency.
- Smaller W/R → faster, more available, weaker consistency.
Example: N=3, W=2, R=2 → balanced and consistent.

## Interview tip
Name the consistency requirement per feature. A "like count" tolerates eventual
consistency; a "bank balance" needs strong consistency. Don't apply one model everywhere.
