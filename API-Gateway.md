**Port:** 8080  
**Build:** `api-gateway/`  
**Framework:** Spring Cloud Gateway (WebFlux / reactive)

The api-gateway is the single entry point for all client traffic. It handles JWT authentication, CORS, circuit breaking, and route dispatch. No business logic lives here.

---

## Routing

Routes are declared in `config-repo/api-gateway.yaml` and resolved via Eureka client-side load balancing (`lb://` URIs):

| Path prefix | Upstream service |
|---|---|
| `/api/auth/**` | user-service |
| `/api/users/**` | user-service |
| `/api/books/**` | book-service |
| `/api/loans/**` | loan-service |
| `/api/recommendations/**` | recommendation-service |

All other paths return a `404 Route not found` JSON error.

---

## JWT authentication filter

A `GlobalFilter` runs on every matched route. It:

1. Skips authentication for **OPTIONS** requests (CORS preflight) and any path under `/api/auth/`, `/actuator/`, `/swagger-ui/`, or `/v3/api-docs`.
2. Requires an `Authorization: Bearer <token>` header on all other requests.
3. Validates the JWT signature (HMAC-SHA, key from `APP_JWT_SECRET`) and issuer (`APP_JWT_ISSUER`).
4. **Removes** any incoming `X-Authenticated-User`, `X-Authenticated-Role`, and `X-Authenticated-User-Id` headers to prevent header injection attacks.
5. **Sets** those headers from the verified JWT claims before forwarding the request.

### Error responses

All 401 responses from the gateway follow a consistent JSON shape:

```json
{
  "timestamp": "2026-04-20T12:00:00Z",
  "status": 401,
  "error": "Unauthorized",
  "message": "Authentication token is required",
  "path": "/api/users/me",
  "requestId": "abc-123"
}
```

| Scenario | Message |
|---|---|
| No `Authorization` header | `Authentication token is required` |
| Non-Bearer scheme | `Invalid authentication token` |
| Empty Bearer value | `Invalid authentication token` |
| Bad signature / malformed JWT | `Invalid authentication token` |
| Expired token | `Token has expired` |

---

## CORS

CORS is configured in `config-repo/api-gateway.yaml`. The allowed origin is controlled by `APP_FRONTEND_ORIGIN` (default `http://localhost:3000`).

```yaml
globalcors:
  cors-configurations:
    '[/**]':
      allowed-origins:
        - ${APP_FRONTEND_ORIGIN:http://localhost:3000}
      allowed-methods: [GET, POST, PUT, PATCH, DELETE, OPTIONS]
      allowed-headers: ["*"]
      allow-credentials: true
```

---

## Circuit breakers

Each route has a named circuit breaker (backed by Resilience4j). On open, requests are forwarded to `/fallback`, which returns a `503 Service Unavailable` JSON response.

Global defaults (configured in `GatewayCircuitBreakerConfig`):

| Setting | Value |
|---|---|
| Sliding window type | COUNT_BASED |
| Sliding window size | 10 |
| Failure rate threshold | 50% |
| Wait in open state | 30 s |
| Half-open probe calls | 3 |
| Call timeout | 5 s |

---

## Identity headers forwarded to downstream services

| Header | Value |
|---|---|
| `X-Authenticated-User` | User's email address |
| `X-Authenticated-Role` | `USER`, `STAFF`, or `ADMIN` |
| `X-Authenticated-User-Id` | Numeric user ID |

---

## OpenAPI / Swagger

The gateway aggregates the OpenAPI specs from all downstream services. The combined UI is available at:

```
http://localhost:8080/swagger-ui.html
```

---

## Configuration

| Environment variable | Default | Description |
|---|---|---|
| `APP_JWT_SECRET` | (long dev secret) | HMAC-SHA signing key — must be ≥ 256 bits |
| `APP_JWT_ISSUER` | `elibrary-user-service` | Expected `iss` claim in the JWT |
| `APP_FRONTEND_ORIGIN` | `http://localhost:3000` | CORS allowed origin |
| `SPRING_CONFIG_IMPORT` | — | Config server URL |
| `EUREKA_DEFAULT_ZONE` | — | Eureka registry URL |
