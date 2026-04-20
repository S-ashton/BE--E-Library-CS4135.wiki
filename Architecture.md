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

```
Browser / Frontend (http://localhost:3000)
        │
        ▼
  [Traefik]  ← TLS termination (production) / plain HTTP (local)
        │
        ▼
  [api-gateway :8080]
    ├── JWT validation (GlobalFilter)
    ├── Strips & rewrites X-Authenticated-* headers
    ├── Circuit breaker per downstream service
    └── Routes by path prefix:
         /api/auth/**  /api/users/**  → user-service  :8081
         /api/books/**                → book-service   :8082
         /api/loans/**                → loan-service   :8083
         /api/recommendations/**      → recommendation-service :8084
```

Downstream services **never** validate JWTs themselves. They trust the `X-Authenticated-User`, `X-Authenticated-Role`, and `X-Authenticated-User-Id` headers injected by the gateway.

---

## Service dependency graph

```
                        ┌─────────────┐
                        │ config-server│
                        └──────┬──────┘
                               │  (all services fetch config on startup)
                        ┌──────▼──────┐
                        │discovery-srv │
                        └──────┬──────┘
                               │  (all services register here)
          ┌────────────────────┼────────────────────┐
          │                    │                    │
   ┌──────▼──────┐    ┌────────▼──────┐   ┌────────▼──────┐
   │ user-service │    │ book-service  │   │  loan-service  │
   │   :8081      │    │    :8082      │   │    :8083       │
   └──────┬───────┘    └───────┬───────┘   └────────┬──────┘
          │  JWT issued        │ MinIO               │ book-svc (HTTP)
          │                    │ Elasticsearch       │ user-svc (HTTP via gateway)
          │                    │                     │ Schedulers (overdue/notify)
          │                    │                     │ SendGrid (email)
          │                    └──────────┐          │
          │                    RabbitMQ   │          │
          │                    ◄──────────┘◄─────────┘
          │                               │
          │               ┌───────────────▼──────────┐
          │               │  recommendation-service   │
          │               │        :8084              │
          │               └───────────────┬───────────┘
          │                               │ HTTP embeddings
          │                  ┌────────────▼──────────┐
          │                  │   embedding-service    │
          │                  │      :8000 (Python)    │
          │                  └───────────────────────┘
          │
   ┌──────▼──────┐
   │  PostgreSQL  │  ← userdb / bookdb / loandb (separate databases, same instance)
   └─────────────┘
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
