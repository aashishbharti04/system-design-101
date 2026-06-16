# 📬 Message Queues & Async Processing

[← Index](../README.md)

## Why queues
Decouple producers from consumers so slow or bursty work happens **asynchronously**. The
producer drops a message and moves on; consumers process at their own pace.

**Benefits:** smoothing traffic spikes (buffering), resilience (work survives consumer
crashes), and loose coupling between services.

## When to use
- Sending emails/notifications after a request.
- Processing uploads (video transcoding, image resizing).
- Order processing, billing, analytics pipelines.
- Anything where the user shouldn't wait for the slow part.

## Push vs Pull
- **Push** — broker sends messages to consumers (low latency, risk of overload).
- **Pull** — consumers fetch when ready (natural back-pressure; Kafka works this way).

## Delivery guarantees
- **At-most-once** — may lose messages, never duplicates.
- **At-least-once** — never loses, may duplicate → make consumers **idempotent**.
- **Exactly-once** — ideal but expensive/complex; often approximated.

## Kafka vs RabbitMQ (classic comparison)
- **Kafka** — distributed **log**; high throughput, messages retained and replayable,
  great for streaming/event sourcing and many consumers.
- **RabbitMQ** — traditional **message broker**; flexible routing, per-message ack,
  great for task queues and complex routing.

## Key concepts
- **Back-pressure** — slow consumers shouldn't crash the system; queues absorb bursts but
  can fill up → set limits and shed/alert.
- **Dead-letter queue (DLQ)** — messages that repeatedly fail go here for inspection.
- **Idempotency** — processing the same message twice has the same effect (critical with
  at-least-once delivery).

## Trade-offs
- Adds **eventual consistency** and operational overhead (another system to run).
- Harder to debug (async flows, ordering). Use only where async genuinely helps.
