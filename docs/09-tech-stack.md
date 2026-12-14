# 9. Tech Stack

| Area | Choice | Use |
|---|---|---|
| Frontend | React 18 + TypeScript + Vite; React Router; TanStack Query; Vitest + Testing Library | 3 separate apps (`guest-web`, `partner-portal`, `admin-portal`) |
| Backend | Java 21, Spring Boot 3.3, Spring Web, Validation, Data JPA, Security (OAuth2 resource server) | All services; layers controller→service→repository→entity |
| API | REST/JSON, OpenAPI 3.1, RFC 7807 problem responses | `contracts/openapi` |
| DB | PostgreSQL 16, **Flyway** migrations; one schema/DB per service | Bookings, inventory (row-level atomic updates), etc. |
| Cache | Redis | Search results, hotel pages, rate limits, quote tokens |
| Search | PostgreSQL FTS in MVP → OpenSearch in v1 | search-service read model |
| Messaging | Apache Kafka + **transactional outbox** | Events in `contracts/events` |
| Security | OAuth2/JWT (short-lived access + refresh), RBAC | Roles guest/hotel/admin |
| Platform | Docker, Kubernetes (Kustomize base), Terraform, GitHub Actions | `infra/`, `.github/workflows` |
| Observability | Micrometer → Prometheus, Grafana, OpenTelemetry tracing, JSON logs with `requestId`/`bookingId` | Every service |
| Testing | JUnit 5, Mockito, AssertJ, Testcontainers (integration), Pact-style contract tests, Playwright (E2E), k6 (load) | See `docs/golden-path.md` |
| Integrations | Payment gateway (UPI/cards/wallets), maps/geocoding, SMS/email, push | Behind `client`/adapter ports |
