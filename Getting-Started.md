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
