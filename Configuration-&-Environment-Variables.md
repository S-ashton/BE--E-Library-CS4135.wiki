## How configuration works

All Spring services use **Spring Cloud Config**. On startup each service fetches its configuration from `config-server`, which serves YAML files from the `config-repo/` directory (bind-mounted read-only into the container).

```
config-repo/
  api-gateway.yaml
  book-service.yaml
  loan-service.yaml
  recommendation-service.yml
  user-service.yaml
```

Environment variables injected via Docker Compose override values in these YAML files using Spring's `${VAR:default}` placeholder syntax.

---

## Environment variables reference

All variables have development defaults. **No `.env` file is required to run the project locally.**

Copy `.env.example` to `.env` and uncomment only the variables you want to change.

### Database (PostgreSQL)

| Variable | Default | Used by |
|---|---|---|
| `DB_USERNAME` | `elibrary` | user-service, book-service, loan-service |
| `DB_PASSWORD` | `elibrary-dev-password` | user-service, book-service, loan-service |

### Message broker (RabbitMQ)

| Variable | Default | Used by |
|---|---|---|
| `RABBITMQ_USERNAME` | `elibrary` | All services |
| `RABBITMQ_PASSWORD` | `elibrary-dev-password` | All services |

### Object storage (MinIO)

| Variable | Default | Used by |
|---|---|---|
| `MINIO_USER` | `elibrary` | MinIO container |
| `MINIO_PASSWORD` | `elibrary-dev-password` | MinIO container |
| `MINIO_ACCESS_KEY` | `elibrary` | book-service |
| `MINIO_SECRET_KEY` | `elibrary-dev-password` | book-service |
| `MINIO_BUCKET` | `book-covers` | book-service |
| `MINIO_PUBLIC_URL` | `http://localhost:9000` (override) | book-service |

### JWT

| Variable | Default | Used by |
|---|---|---|
| `APP_JWT_SECRET` | `default-dev-jwt-secret-change-in-production-must-be-at-least-256-bits-long-for-hmac-sha` | api-gateway, user-service |
| `APP_JWT_ISSUER` | `elibrary-user-service` | api-gateway, user-service |
| `APP_JWT_EXPIRATION_SECONDS` | `3600` | user-service |

> The gateway and user-service **must share the same `APP_JWT_SECRET` and `APP_JWT_ISSUER`**.

### CORS

| Variable | Default | Used by |
|---|---|---|
| `APP_FRONTEND_ORIGIN` | `http://localhost:3000` | api-gateway |

### Email (optional)

| Variable | Default | Used by |
|---|---|---|
| `SENDGRID_API_KEY` | _(empty — email disabled)_ | loan-service |
| `SENDGRID_FROM_EMAIL` | _(empty)_ | loan-service |
| `SENDGRID_FROM_NAME` | `E-Library` | loan-service |

### Production / Traefik TLS

| Variable | Default | Used by |
|---|---|---|
| `DOMAIN` | `localhost` | Traefik, api-gateway labels, book-service MinIO URL |
| `ACME_EMAIL` | `admin@example.com` | Traefik Let's Encrypt |

---

## Config-repo YAML files

### `api-gateway.yaml`

Defines Spring Cloud Gateway routes, CORS, circuit breakers for each downstream service, and JWT properties.

### `user-service.yaml`

Database datasource, RabbitMQ connection, JWT properties (`secret`, `expiration-seconds`, `issuer`), user and email event routing keys.

### `book-service.yaml`

Database datasource, RabbitMQ connection, MinIO connection, loan and book event routing keys, loan-service internal URL.

### `loan-service.yaml`

Database datasource, RabbitMQ connection, SendGrid properties, loan/user event routing keys, Resilience4j circuit breaker config for book-service.

### `recommendation-service.yml`

RabbitMQ connection, embedding-service URL, loan/book event queue bindings, Resilience4j circuit breaker config for embedding-service.

---

## Local Spring profile

Services in `src/main/resources/application-local.yaml` define a `local` profile that points datasource URLs and broker hostnames to `localhost` instead of Docker service names. Use this when running a service from your IDE:

```bash
./mvnw spring-boot:run -pl book-service -Dspring-boot.run.profiles=local
```

---

## Production checklist

Before deploying to production, override these variables with real secrets:

- [ ] `APP_JWT_SECRET` — generate a cryptographically random string of ≥ 32 characters
- [ ] `DB_PASSWORD` / `RABBITMQ_PASSWORD` / `MINIO_PASSWORD` — strong unique passwords
- [ ] `DOMAIN` — your public domain name
- [ ] `ACME_EMAIL` — valid email for Let's Encrypt certificate notifications
- [ ] `APP_FRONTEND_ORIGIN` — the exact origin of your deployed frontend
- [ ] `SENDGRID_API_KEY` + `SENDGRID_FROM_EMAIL` — if email notifications are required
