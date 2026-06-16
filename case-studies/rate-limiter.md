# 🚦 Design a Rate Limiter

[← Index](../README.md)

## 1. Requirements
**Functional:** limit a client to N requests per time window (e.g. 100 req/min per user/IP/API
key); reject or delay excess with `429 Too Many Requests`.
**Non-functional:** low latency (it's on every request), accurate, distributed-safe, fault
tolerant (fail open vs closed is a design choice).

## 2. Where it lives
Usually at the **API gateway / middleware** layer, before requests hit your services. State
is kept in a fast shared store like **Redis** so all gateway instances agree.

## 3. Algorithms (know the trade-offs)
- **Fixed window counter** — count requests per fixed window (e.g. per minute). Simple, but
  allows **2× bursts** at window edges.
- **Sliding window log** — store timestamps of each request; count those in the last window.
  Accurate, but memory-heavy.
- **Sliding window counter** — weighted blend of current + previous window. Good accuracy with
  low memory — a common production choice.
- **Token bucket** — tokens refill at a fixed rate; each request consumes one; bucket has a
  max size. Allows controlled bursts. **Most popular.**
- **Leaky bucket** — requests queue and drain at a constant rate. Smooths bursts into a steady
  flow.

## 4. Token bucket — how it works
- Each client has a bucket with capacity `C`, refilled at `r` tokens/sec.
- A request takes 1 token if available, else it's rejected.
- Store `(tokens, lastRefillTime)` per client in Redis; on each request, refill based on
  elapsed time, then try to consume.

## 5. Distributed challenges
- **Race conditions** — two gateway nodes updating the same counter. Use Redis atomic ops
  (`INCR`, Lua scripts) so check-and-decrement is atomic.
- **Latency** — keep the check O(1); colocate Redis near gateways.
- **Failure mode** — if Redis is down, decide to **fail open** (allow traffic, prioritize
  availability) or **fail closed** (block, prioritize protection).

## 6. Response details
Return `429` with headers: `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining` so
clients can back off gracefully.

## Trade-offs recap
Fixed window is simplest but bursty; sliding window is accurate but heavier; token bucket
balances burst tolerance and simplicity, which is why it's the default answer.
