## General approach

```bash
# Check which containers are running and whether they are healthy
docker compose ps

# Tail all logs (Ctrl+C to stop)
docker compose logs -f

# Tail logs for one service
docker compose logs -f api-gateway
docker compose logs -f user-service
```

---

## A service is stuck in "starting" or "unhealthy"

Services use `depends_on: condition: service_healthy` so startup is sequential. If one dependency is unhealthy, everything that depends on it waits.

**Most common causes and fixes:**

### Elasticsearch takes too long on first run

Elasticsearch needs extra memory and can take 60–90 seconds on first boot.

```bash
docker compose logs -f elasticsearch
```

Wait until you see `"message":"started"` before restarting other services. If it never becomes healthy:

```bash
# Increase Docker Desktop memory to at least 4 GB
# (Docker Desktop → Settings → Resources → Memory)
docker compose restart elasticsearch
```

### embedding-service downloads model on first run

The embedding-service downloads a ~400 MB BERT model (`all-mpnet-base-v2`) on first startup. This can take several minutes depending on your connection. It will appear unhealthy until the download completes.

```bash
docker compose logs -f embedding-service
```

Wait for `Application startup complete` before worrying.

### config-server or discovery-server not healthy

All Spring services depend on these two. If they fail:

```bash
docker compose logs -f config-server
docker compose logs -f discovery-server
```

Common cause: the `config-repo/` directory was not cloned correctly. Verify the YAML files exist:

```bash
ls config-repo/
# Should contain: api-gateway.yaml, book-service.yaml, loan-service.yaml, etc.
```

---

## Port conflict — "address already in use"

The override file publishes several ports to `localhost`. If another process is using one of them:

```bash
# Find what is using port 5432 (example)
netstat -ano | findstr :5432       # Windows
lsof -i :5432                       # macOS/Linux
```

Either stop the conflicting process or override the host port in a local `.env`:

```env
# .env  — map postgres to a different host port
```

Or edit `docker-compose.override.yaml` temporarily.

---

## Cannot reach http://localhost:8080

1. Confirm the gateway is running and healthy:
   ```bash
   docker compose ps api-gateway
   ```
2. Check it registered with Eureka: http://localhost:8761 — the gateway and all downstream services should appear.
3. Check gateway logs for startup errors:
   ```bash
   docker compose logs -f api-gateway
   ```

---

## 401 Unauthorized on every request

**Symptom:** Every API call returns `Authentication token is required` even when supplying a token.

**Causes:**

- The token was issued with a different `APP_JWT_SECRET` than the gateway is currently using. This happens if you change the secret while a session is active. Log out, log in again to get a fresh token.
- The token has expired (default TTL is 1 hour). Log in again.
- You are sending the header as `Authorization: <token>` instead of `Authorization: Bearer <token>`.

---

## 503 Service Unavailable from the gateway

The circuit breaker for a downstream service has opened. This means that service returned errors on 5 of the last 10 calls.

```bash
# Check the circuit breaker state
curl http://localhost:8080/actuator/circuitbreakers

# Check the failing service's logs
docker compose logs -f book-service   # (or whichever service)
```

The breaker will automatically transition to HALF_OPEN after 30 seconds and close again once the service recovers.

---

## Book cover images not loading

In local development, cover image URLs are `http://localhost:9000/book-covers/...` (set by `docker-compose.override.yaml`). If images 404:

1. Check MinIO is running: http://localhost:9001 (user: `elibrary`, pass: `elibrary-dev-password`).
2. Confirm the `book-covers` bucket exists in the MinIO console. If not, restart book-service — it creates the bucket on startup.
3. Confirm `MINIO_PUBLIC_URL` in the override file is `http://localhost:9000`.

---

## RabbitMQ messages not being processed

1. Open the management UI: http://localhost:15672 (user: `elibrary`, pass: `elibrary-dev-password`).
2. Check the **Queues** tab — messages should be in the queue and the consumer count should be > 0.
3. If the queue has messages but no consumers, the consuming service is probably unhealthy:
   ```bash
   docker compose logs -f recommendation-service
   ```

---

## Recommendations always return empty

The recommendation-service builds its dataset from `data/books.json` and `data/loans.json`, which are populated via RabbitMQ events. These files start empty.

**To populate books:** add at least one book via `POST /api/books/addTitle` — the `book.added` event will update the file.

**To get personalised recommendations:** the user must have at least one active or returned loan. Without borrow history the service returns a popularity fallback (most-borrowed books). If that is also empty, it returns an empty list.

---

## Wiping all data and starting fresh

```bash
docker compose down -v
docker compose up --build -d
```

`-v` removes named volumes (`pgdata`, `minio-data`, `letsencrypt`). All database records, uploaded covers, and MinIO data will be lost.

---

## Running `./mvnw` fails on Windows

If you see `Permission denied` or the script is not recognised:

```powershell
# Use the .cmd wrapper instead
mvnw.cmd spring-boot:run -pl book-service -Dspring-boot.run.profiles=local
```

Or run Maven directly if it is installed:

```bash
mvn spring-boot:run -pl book-service -Dspring-boot.run.profiles=local
```

---

## Checking service health manually

Each service exposes a Spring Boot Actuator health endpoint:

| Service | Health URL |
|---|---|
| api-gateway | http://localhost:8080/actuator/health |
| user-service | http://localhost:8081/actuator/health |
| book-service | http://localhost:8082/actuator/health |
| loan-service | http://localhost:8083/actuator/health |
| recommendation-service | http://localhost:8084/actuator/health |
| embedding-service | http://localhost:8000/health |
| config-server | http://localhost:8888/actuator/health |
| discovery-server | http://localhost:8761/actuator/health |

A healthy response looks like: `{ "status": "UP" }`.
