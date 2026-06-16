# ⚖️ Load Balancing

[← Index](../README.md)

## What it does
Distributes incoming traffic across multiple servers so no single one is overwhelmed,
improving **throughput, availability, and fault tolerance**.

## Algorithms
- **Round robin** — rotate through servers in order. Simple; ignores load.
- **Weighted round robin** — give bigger servers more traffic.
- **Least connections** — send to the server with the fewest active connections. Good for
  long-lived requests.
- **IP hash** — route by client IP (sticky-ish sessions without shared state).
- **Consistent hashing** — minimizes remapping when servers are added/removed (used for
  caches and sharding).

## L4 vs L7 load balancing
- **Layer 4 (transport)** — routes by IP/port. Fast, protocol-agnostic, no payload inspection.
- **Layer 7 (application)** — routes by HTTP content (path, headers, cookies). Enables smart
  routing, SSL termination, and A/B testing, at higher cost.

## Health checks
The LB periodically pings servers and stops routing to unhealthy ones. Combined with
multiple LBs (active-passive or DNS round robin), this removes single points of failure.

## Sticky sessions
Pin a user to one server (via cookie) when state is local. Avoid if possible — it hurts
even load distribution. Prefer **stateless** servers + shared session store.

## Trade-offs
- The LB itself can become a **single point of failure** → run redundant LBs.
- L7 is more flexible but adds latency vs L4.
- Consistent hashing adds complexity but is worth it for caches/shards.
