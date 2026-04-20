The E-Library stack is divided into **three isolated Docker bridge networks**. This is the primary network-level security boundary of the system — it is not just a naming convention, it is enforced by Docker's networking layer. Containers on different networks cannot communicate unless they share at least one network in common.

---

## The three networks

| Network name | Docker name | Purpose |
|---|---|---|
| `public` | `elibrary-public` | Internet-facing edge — only Traefik and the api-gateway live here |
| `internal` | `elibrary-internal` | Service mesh — all application services communicate here |
| `data` | `elibrary-data` | Data plane — application services talk to databases and brokers here |

---

## Container network membership

| Container | public | internal | data |
|---|:---:|:---:|:---:|
| **traefik** | ✓ | | |
| **api-gateway** | ✓ | ✓ | |
| **user-service** | | ✓ | ✓ |
| **book-service** | | ✓ | ✓ |
| **loan-service** | | ✓ | ✓ |
| **recommendation-service** | | ✓ | ✓ |
| **embedding-service** | | ✓ | |
| **config-server** | | ✓ | |
| **discovery-server** | | ✓ | |
| **rabbitmq** | | ✓ | ✓ |
| **minio** | ✓ | ✓ | ✓ |
| **postgres** | | | ✓ |
| **elasticsearch** | | | ✓ |

---

## What each boundary enforces

### `public` — the internet-facing edge

Only **Traefik**, the **api-gateway**, and **MinIO** are attached to this network.

- Traefik listens on ports 80 and 443 and is the only container with published ports in the base compose file.
- Traefik routes incoming HTTPS traffic to the api-gateway (all `/api/*` traffic) and to MinIO (all `/storage/*` traffic for book cover images).
- **No other container is reachable from outside Docker.** Even if an attacker were on the same host, they could not reach user-service, postgres, rabbitmq, or Elasticsearch via the public network — those containers are simply not attached to it.

### `internal` — the service mesh

All application services and infrastructure services (config-server, discovery-server, rabbitmq) share this network. This allows:

- Services to register with and query Eureka.
- Services to fetch configuration from config-server.
- Services to call each other over HTTP (e.g., loan-service → book-service).
- Services to publish and consume RabbitMQ messages.

**Postgres and Elasticsearch are not on this network.** Application services cannot accidentally open a direct database connection using the service mesh — they must go through the `data` network, which is a deliberate boundary.

### `data` — the data plane

Application services that own persistent state (user-service, book-service, loan-service, recommendation-service) and the infrastructure they depend on (postgres, elasticsearch, rabbitmq, minio) share this network.

**Traefik and the api-gateway are not on this network.** Even if the gateway were fully compromised, it could not directly query postgres or Elasticsearch — it has no route to them.

---

## Why only the gateway is exposed externally

### Single point of authentication

All authentication and authorisation decisions are centralised in the api-gateway's JWT `GlobalFilter`. Because no other service is reachable from outside Docker:

- A request can only reach user-service, book-service, loan-service, or recommendation-service if it has already been examined by the gateway.
- The gateway strips any incoming `X-Authenticated-*` headers and rewrites them from the verified JWT claims. A caller cannot forge their identity by sending a crafted header directly to a downstream service — there is no external path to those services at all.

### Reduced attack surface

Each additional externally-reachable service is a potential entry point for attacks (unauthenticated endpoints, dependency vulnerabilities, misconfigured actuators, etc.). By funnelling all external traffic through a single well-defined gateway:

- Only one service needs hardened TLS configuration and certificate management (handled by Traefik).
- Only one service needs to handle authentication edge cases (expired tokens, malformed headers, unknown routes).
- Downstream services can be written assuming all requests have been authenticated — they trust the `X-Authenticated-*` headers without needing their own JWT libraries or security config.

### Defence in depth

The network isolation adds a second layer of protection beyond the gateway's JWT filter. Even if:

- A bug in the gateway allowed a request through without a valid JWT, the downstream service would receive the injected identity headers (or none at all) and could still apply its own role checks.
- A misconfiguration temporarily exposed an actuator endpoint on the gateway itself, an attacker would still have no route to the database or message broker.

---

## Visualised

```
                          INTERNET
                             │
                    ┌────────▼────────┐
                    │    Traefik      │  ports 80/443
                    │  (TLS termination) │
                    └────────┬────────┘
                  ╔══════════╪══════════╗
                  ║  public  │ network  ║
                  ║          │          ║
                  ║  ┌───────▼────────┐ ║
                  ║  │  api-gateway   │ ║  (also on internal)
                  ║  └───────┬────────┘ ║
                  ║      MinIO (static) ║  (also on internal + data)
                  ╚══════════╪══════════╝
                             │
                  ╔══════════╪══════════════════════════╗
                  ║  internal network                   ║
                  ║                                     ║
                  ║  user-service   book-service        ║
                  ║  loan-service   recommendation-svc  ║
                  ║  embedding-svc  config-server       ║
                  ║  discovery-server   rabbitmq        ║
                  ╚══════════╪══════════════════════════╝
                             │ (only services with data access)
                  ╔══════════╪══════════════════════════╗
                  ║  data network                       ║
                  ║                                     ║
                  ║  user-service   book-service        ║
                  ║  loan-service   recommendation-svc  ║
                  ║  rabbitmq   minio                   ║
                  ║  postgres   elasticsearch           ║
                  ╚═════════════════════════════════════╝
```

**Postgres and Elasticsearch are only ever reachable by services on the `data` network. They have no path to the internet and no path to Traefik or the gateway.**

---

## Local development note

`docker-compose.override.yaml` publishes additional ports directly to `localhost` (e.g., `5432:5432` for Postgres, `15672:15672` for RabbitMQ). This is purely a developer convenience — it allows tools like pgAdmin, the RabbitMQ management UI, and local IDE-run services to connect without going through Docker's internal DNS.

**These port bindings are only applied when using the override file (the default for `docker compose up`).** In production, the override file is excluded:

```bash
docker compose -f docker-compose.yaml up -d
```

This removes all direct port bindings except ports 80 and 443 on Traefik, restoring the full network isolation described above.
