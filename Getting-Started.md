## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Docker Desktop | Latest | Compose v2 must be enabled |
| Java 21 + Maven | 21 LTS | Only needed to run a service outside Docker |
| Git | Any | — |

---

## Clone the repository

```bash
git clone <repo-url>
cd BE--E-Library-CS4135
```

No `.env` file is needed. Every variable has a sensible development default built into `docker-compose.yaml`. See [Configuration & Environment Variables](Configuration-and-Environment-Variables) if you need to override anything.

---

## Run everything in Docker

```bash
# Build images and start all services
docker compose up --build -d

# Follow logs
docker compose logs -f

# Stop and remove containers (data volumes are preserved)
docker compose down

# Stop and wipe all data volumes
docker compose down -v
```

`docker-compose.override.yaml` is picked up automatically in development. It exposes all service ports to `localhost` and sets MinIO's public URL to `http://localhost:9000`.

> **First startup** takes a few minutes. Services wait for their dependencies to become healthy before starting. Elasticsearch and the embedding-service (which downloads a 400 MB BERT model on first boot) have the longest start times.

---

## Useful local URLs

| URL | Purpose |
|---|---|
| http://localhost:8080 | API Gateway — all client traffic goes here |
| http://localhost:8080/swagger-ui.html | Aggregated OpenAPI UI |
| http://localhost:8761 | Eureka dashboard |
| http://localhost:9001 | MinIO console (`elibrary` / `elibrary-dev-password`) |
| http://localhost:15672 | RabbitMQ management UI (same credentials) |

---

## Using the API Documentation (Swagger UI)

The API Gateway exposes an aggregated Swagger UI covering all four services at http://localhost:8080/swagger-ui.html.

### Switching between services

Use the **selector dropdown** in the top-right corner to switch between:
- `user-service` — registration, login, profile
- `book-service` — catalogue, search, cover images
- `loan-service` — borrow, return, loan history
- `recommendation-service` — personalised book recommendations

### Authenticating in the UI

Most endpoints require a JWT. To test them:

1. Select **user-service** from the dropdown.
2. Expand `POST /api/auth/login` and click **Try it out**.
3. Submit your credentials — copy the `accessToken` from the response body.
4. Click the **Authorize** button (padlock icon, top of the page).
5. Paste the token into the **bearerAuth** field (do **not** include the `Bearer ` prefix — the UI adds it automatically) and click **Authorize**.
6. Switch to any other service — the token persists for the session.

> The access token expires after 1 hour. If you start getting `401 Unauthorized`, repeat steps 1–5 with a fresh token.

### Direct service specs

Each service also exposes its own spec, accessible via the gateway:

| Spec URL | Service |
|---|---|
| http://localhost:8080/v3/api-docs/user-service | User Service |
| http://localhost:8080/v3/api-docs/book-service | Book Service |
| http://localhost:8080/v3/api-docs/loan-service | Loan Service |
| http://localhost:8080/v3/api-docs/recommendation-service | Recommendation Service |

---

## Run a single service outside Docker (IDE / hot-reload)

Start only the infrastructure first, then run the service with the `local` Spring profile. The local profile points to `localhost` ports instead of Docker service names.

```bash
# 1. Start infrastructure
docker compose up postgres elasticsearch rabbitmq minio config-server discovery-server -d

# 2. Run a service (example: book-service)
./mvnw spring-boot:run -pl book-service -Dspring-boot.run.profiles=local
```

Repeat step 2 for any other services you want to run outside Docker.

---

## Production deployment (Traefik + TLS)

The default `docker compose` command uses both `docker-compose.yaml` and `docker-compose.override.yaml`. For production, use only the base file:

```bash
docker compose -f docker-compose.yaml up -d
```

Traefik is included in the base compose file and will obtain a Let's Encrypt certificate automatically. You must supply:

```env
DOMAIN=api.yourdomain.com
ACME_EMAIL=admin@yourdomain.com
```

See [Configuration & Environment Variables](Configuration-and-Environment-Variables) for the full list of production variables.

---

## Running tests

```bash
# All services
./mvnw test

# Single service
./mvnw test -pl api-gateway
```

See [Testing](Testing) for Postman collections and circuit-breaker test scripts.


| Tool | Version | Notes |
|---|---|---|
| Docker Desktop | Latest | Compose v2 must be enabled |
| Java 21 + Maven | 21 LTS | Only needed to run a service outside Docker |
| Git | Any | — |

---

## Clone the repository

```bash
git clone <repo-url>
cd BE--E-Library-CS4135
```

No `.env` file is needed. Every variable has a sensible development default built into `docker-compose.yaml`. See [Configuration & Environment Variables](Configuration-and-Environment-Variables) if you need to override anything.

---

## Run everything in Docker

```bash
# Build images and start all services
docker compose up --build -d

# Follow logs
docker compose logs -f

# Stop and remove containers (data volumes are preserved)
docker compose down

# Stop and wipe all data volumes
docker compose down -v
```

`docker-compose.override.yaml` is picked up automatically in development. It exposes all service ports to `localhost` and sets MinIO's public URL to `http://localhost:9000`.

> **First startup** takes a few minutes. Services wait for their dependencies to become healthy before starting. Elasticsearch and the embedding-service (which downloads a ~400 MB BERT model on first boot) have the longest start times.

---

## Useful local URLs

| URL | Purpose |
|---|---|
| http://localhost:8080 | API Gateway — all client traffic goes here |
| http://localhost:8080/swagger-ui.html | Aggregated OpenAPI UI |
| http://localhost:8761 | Eureka dashboard |
| http://localhost:9001 | MinIO console (`elibrary` / `elibrary-dev-password`) |
| http://localhost:15672 | RabbitMQ management UI (same credentials) |

---

## Run a single service outside Docker (IDE / hot-reload)

Start only the infrastructure first, then run the service with the `local` Spring profile. The local profile points to `localhost` ports instead of Docker service names.

```bash
# Start only infrastructure (no Spring services)
docker compose up -d postgres elasticsearch rabbitmq minio config-server discovery-server

# Run a service with the local profile (Maven)
./mvnw spring-boot:run -pl book-service -Dspring-boot.run.profiles=local

# Or set the active profile in your IDE run configuration:
#   Spring Boot run → Active profiles: local
```

---

## Production deploy (no override file)

```bash
# Uses only docker-compose.yaml — no ports exposed directly, Traefik handles TLS
docker compose -f docker-compose.yaml up --build -d
```

Set the following environment variables (or a `.env` file) before deploying:

| Variable | Purpose |
|---|---|
| `APP_JWT_SECRET` | HS256 signing key (min 256 bits) |
| `APP_FRONTEND_ORIGIN` | CORS allowed origin (your frontend URL) |
| `APP_BASE_URL` | Public API Gateway URL used in OpenAPI server entries |
| `DOMAIN` | Your domain name for Traefik TLS |
| `ACME_EMAIL` | Email for Let's Encrypt certificate registration |
| `SENDGRID_API_KEY` | SendGrid key for email notifications (optional) |

See [Configuration & Environment Variables](Configuration-and-Environment-Variables) for the full list.

---

## Using the API Documentation (Swagger UI)

The API Gateway exposes an aggregated Swagger UI covering all four services.

**URL:** http://localhost:8080/swagger-ui.html

### Switching between services

Use the **selector dropdown** in the top-right corner to switch between:
- `user-service` — registration, login, profile
- `book-service` — catalogue, search, cover images
- `loan-service` — borrow, return, loan history
- `recommendation-service` — personalised book recommendations

### Authenticating in the UI

Most endpoints require a JWT. To test them:

1. Select **user-service** from the dropdown.
2. Expand `POST /api/auth/login` and click **Try it out**.
3. Submit your credentials — copy the `accessToken` from the response body.
4. Click the **Authorize** button (padlock icon, top of the page).
5. Paste the token into the **bearerAuth** field (do **not** include the `Bearer ` prefix — the UI adds it automatically) and click **Authorize**.
6. Switch to any other service — the token persists for the session.

> The access token expires after 1 hour. If you start getting `401 Unauthorized`, repeat steps 1–5 with a fresh token.

### Direct service specs

Each service also exposes its own spec, accessible via the gateway:

| Spec URL | Service |
|---|---|
| http://localhost:8080/v3/api-docs/user-service | User Service |
| http://localhost:8080/v3/api-docs/book-service | Book Service |
| http://localhost:8080/v3/api-docs/loan-service | Loan Service |
| http://localhost:8080/v3/api-docs/recommendation-service | Recommendation Service |
