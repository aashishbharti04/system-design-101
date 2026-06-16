# 🗄️ Databases

[← Index](../README.md)

## SQL vs NoSQL
- **SQL (relational)** — structured schema, joins, strong ACID transactions. Best for
  complex relationships and consistency (banking, orders). e.g. PostgreSQL, MySQL.
- **NoSQL** — flexible schema, horizontal scaling, high throughput, eventual consistency.
  Types: key-value (Redis), document (MongoDB), wide-column (Cassandra), graph (Neo4j).

> Pick by access pattern, not hype. Need transactions/joins → SQL. Need massive scale and
> flexible data → NoSQL.

## Replication
Copy data across multiple nodes for **availability** and **read scaling**.
- **Leader–follower (master–slave)** — writes go to the leader, reads can hit followers.
  Followers lag slightly (replication lag → stale reads).
- **Multi-leader / leader-less** — higher availability, but conflict resolution is needed.

## Sharding (partitioning)
Split data across nodes to scale **writes** and storage beyond one machine.
- **Range-based** — partition by key range (simple; risk of hot spots).
- **Hash-based** — hash the key for even distribution (loses range queries).
- **Consistent hashing** — minimizes data movement when nodes change.

**Challenges:** cross-shard joins/transactions are hard; choosing a good **shard key** is
critical to avoid hotspots; rebalancing is operationally painful.

## Indexing
A data structure (usually a **B+ tree**) that speeds reads at the cost of slower writes and
extra storage. Index the columns you filter/sort by. Don't over-index write-heavy tables.

## SQL vs NoSQL consistency
SQL favors strong consistency; many NoSQL stores favor availability with **eventual
consistency** (see [CAP & consistency](cap-and-consistency.md)).

## Trade-offs to mention
- Replication scales reads, not writes; sharding scales writes but adds complexity.
- Denormalization speeds reads but risks inconsistency.
- Every "just add a database" answer should name the **data model** and **access pattern**.
