# Project Status

_Last updated: 2026-12-26_

## Phase tracker
| # | Phase | Status |
|---|---|---|
| 1 | Architecture, requirements, repo structure | In progress (skeleton delivered, awaiting local verification) |
| 2 | Project initialization and infrastructure | Pending |
| 3 | User, Product, Inventory services | Pending |
| 4 | Cart, Order services | Pending |
| 5 | Payment, Notification services | Pending |
| 6 | OpenFeign and API Gateway | Pending |
| 7 | Kafka, RabbitMQ, event-driven | Pending |
| 8 | Saga and distributed transactions | Pending |
| 9 | Redis, Resilience4j, security | Pending |
| 10 | Testing and integration | Pending |
| 11 | Docker and Compose | Pending |
| 12 | Kubernetes | Pending |
| 13 | Monitoring, logging, tracing | Pending |
| 14 | CI/CD and final docs | Pending |

## Files created (Phase 1)
pom.xml, common/pom.xml, common/src/main/java/com/shop/common/package-info.java, README.md,
PROJECT_STATUS.md, .gitignore, .gitattributes, .editorconfig, docs/architecture.md,
docs/adr/0001-initial-architecture-decisions.md, docs/windows-setup.md, empty module folders.

## Architectural decisions
See docs/adr/0001-initial-architecture-decisions.md.

## Known issues
- Boot 3.5.9 and Spring Cloud 2025.0.0 in the parent POM were not verified against Maven Central
  from the authoring environment. Bump to the latest 3.5.x / 2025.0.x patches via start.spring.io.
- Nothing has been compiled or run yet.

## Next steps
1. Run the verification commands in docs/windows-setup.md and report any failures.
2. Phase 2: Docker Compose infra (Postgres, Redis, Kafka KRaft, RabbitMQ), Config Server, Eureka.
