# ADR-0001: Initial architecture decisions (approved 2026-12-26)

| # | Decision | Alternative considered | Rationale |
|---|---|---|---|
| 1 | Spring Boot 3.5.x + Spring Cloud 2025.0.x | Boot 4.x + Cloud 2025.1.x | Matches the requested 3.x line; Cloud train must match Boot line. |
| 2 | Orchestrated saga in Order Service | Choreography | One place holds saga state, timeouts and compensation; easier to reason about and debug. |
| 3 | Kafka for commands/events, RabbitMQ for notification delivery tasks | Kafka only | Kafka suits ordered, replayable streams; RabbitMQ suits per-message retry/TTL/DLQ task queues. |
| 4 | Cart in PostgreSQL, Redis as cache | Redis only | Durable source of truth; Redis accelerates reads. |
| 5 | Eureka locally, Kubernetes DNS in Phase 12 | Kubernetes-only | Teaches client-side discovery; replaced by platform discovery on K8s. |
| 6 | Config Server with local config-repo folder | Git backend from day one | Simple start; can switch to Git backend later. |
| 7 | Transactional outbox + idempotent consumers (processed_messages) | Dual writes | Avoids lost/phantom events; at-least-once plus idempotency gives effectively-once processing. |
| 8 | Database per service, one Postgres container locally with separate DBs | Shared schema | Preserves service autonomy. |
| 9 | RS256 JWT issued by User Service, validated at Gateway and services | HS256 shared secret | No shared secret between services. |
| 10 | `common` module holds contracts and utilities only | Shared entities | Prevents a distributed monolith. |
