# Architecture

## Network topology

Three Docker networks isolate traffic by concern:

| Network | Name | Members |
|---|---|---|
| `public` | `elibrary-public` | Traefik, api-gateway, MinIO |
| `internal` | `elibrary-internal` | All application services + config/discovery/rabbitmq |
| `data` | `elibrary-data` | Application services + PostgreSQL, Elasticsearch, RabbitMQ, MinIO |

The frontend can only reach the **api-gateway** (and MinIO for static assets via Traefik). Backend services are not directly reachable from outside Docker.

---

## Request flow

```mermaid
flowchart TD
    browser["Browser / Frontend<br/>(http://localhost:3000)"] --> traefik["Traefik<br/>TLS termination (production)<br/>Plain HTTP (local)"]
    traefik --> gateway

    subgraph gateway["api-gateway :8080"]
        direction TB
        jwt["JWT validation<br/>(GlobalFilter)"]
        headers["Strips & rewrites<br/>X-Authenticated-* headers"]
        cb["Circuit breaker per downstream service"]
    end

    gateway -->|/api/auth/**<br/>/api/users/**| user["user-service :8081"]
    gateway -->|/api/books/**| book["book-service :8082"]
    gateway -->|/api/loans/**| loan["loan-service :8083"]
    gateway -->|/api/recommendations/**| rec["recommendation-service :8084"]

```

Downstream services **never** validate JWTs themselves. They trust the `X-Authenticated-User`, `X-Authenticated-Role`, and `X-Authenticated-User-Id` headers injected by the gateway.

---

## Service dependency graph

```mermaid
flowchart TD
    config["config-server"]
    discovery["discovery-srv"]
    user["user-service :8081"]
    book["book-service :8082"]
    loan["loan-service :8083"]
    rec["recommendation-service :8084"]
    embed["embedding-service :8000 Python"]
    postgres["PostgreSQL userdb / bookdb / loandb same instance"]
    minio["MinIO"]
    es["Elasticsearch"]
    rabbit["RabbitMQ"]
    sendgrid["SendGrid"]
    sched["Schedulers overdue / notify"]

    config -->|startup config| discovery

    discovery -->|service registration| user
    discovery -->|service registration| book
    discovery -->|service registration| loan
    discovery -->|service registration| rec

    user -->|uses| postgres
    book -->|uses| postgres
    loan -->|uses| postgres

    book -->|stores files| minio
    book -->|indexes| es
    book -->|publishes| rabbit

    loan -->|book-svc HTTP| book
    loan -->|user-svc via gateway| user
    loan -->|publishes| rabbit
    loan -->|email| sendgrid
    loan -->|overdue notify| sched

    rabbit -->|consumed by| rec
    rec -->|HTTP embeddings| embed

```

---

## Key design patterns

### Centralised configuration
All Spring services fetch their configuration from **config-server** on startup via `SPRING_CONFIG_IMPORT`. The YAML source files live in `config-repo/` and are bind-mounted into the config-server container.

### Service discovery
All Spring services register with **Eureka** and use client-side load balancing (`lb://service-name` URIs in the gateway routes).

### Circuit breakers
The gateway uses **Resilience4j** (via Spring Cloud Circuit Breaker) with the following defaults:
- Sliding window: 10 calls (count-based)
- Failure threshold: 50%
- Open state: 30 seconds
- Timeout per call: 5 seconds
- Half-open probe calls: 3

Individual services (loan-service, recommendation-service) have their own Resilience4j instances with tuned thresholds.

### Identity propagation
The gateway validates the JWT and strips any incoming `X-Authenticated-*` headers before injecting its own. Downstream services read identity from these trusted headers rather than parsing tokens themselves.

### Asynchronous messaging
RabbitMQ is used for loosely-coupled, at-least-once event delivery between services. See [Messaging & Events](Messaging-and-Events) for the full event catalogue.

### Data isolation
Each application service owns its own PostgreSQL database (`userdb`, `bookdb`, `loandb`). Cross-service data needs are satisfied via HTTP calls or asynchronous events — never by shared database access.
