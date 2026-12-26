# E-commerce Microservices Platform

Enterprise-style, event-driven e-commerce platform built to practise and defend production-grade
Java backend architecture.

**Stack:** Java 17, Spring Boot 3.5.x, Spring Cloud 2025.0.x, Gateway, OpenFeign, Kafka, RabbitMQ,
PostgreSQL, Redis, Resilience4j, Docker/Compose, Kubernetes, Prometheus, Grafana, OpenTelemetry, Zipkin.

## Services
| Service | Role |
|---|---|
| api-gateway | Routing, JWT validation, rate limiting, correlation ID |
| discovery-server | Eureka registry |
| config-server | Centralised configuration |
| user-service | Registration, login, JWT issuing |
| product-service | Catalog, Redis cache |
| inventory-service | Stock, reservations (optimistic locking) |
| cart-service | Carts |
| order-service | Orders, saga orchestrator, outbox |
| payment-service | Simulated payments |
| notification-service | Kafka in, RabbitMQ delivery |

## Docs
- [Architecture](docs/architecture.md)
- [Architecture decisions](docs/adr/0001-initial-architecture-decisions.md)
- [Windows setup](docs/windows-setup.md)
- [Project status](PROJECT_STATUS.md)

## Build
```bat
mvn -v
mvn clean verify
```
(Run instructions per service are added as each service is implemented.)
