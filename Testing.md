## Unit tests

Each Spring Boot service has a test suite under `src/test/`. Tests are written with JUnit 5 and Spring's test support.

```bash
# Run all tests across all modules
./mvnw test

# Run tests for a single service
./mvnw test -pl api-gateway
./mvnw test -pl user-service
./mvnw test -pl book-service
./mvnw test -pl loan-service
./mvnw test -pl recommendation-service
```

Test reports are written to `<service>/target/surefire-reports/`.

---

## Postman collections

End-to-end collections are in the `postman/` directory. They require all services to be running (`docker compose up -d`).

| Collection | Coverage |
|---|---|
| `Gateway-End-To-End.json` | JWT filter (accept/reject), CORS preflights, route coverage, 401/404 error shapes |
| `User-End-To-End.json` | Registration, login, profile management, role management, refresh/logout |
| `Book-End-To-End.json` | Add title, add copy, search, update, delete, status changes |
| `Loan-End-To-End.json` | Borrow, return, loan history, active loans (staff), duplicate/unavailable handling |
| `Recommendation-End-To-End.json` | Recommendations with/without borrow history, limit parameter |
| `E-Library_End-To-End.json` | Full cross-service happy-path flow (register → login → borrow → return → recommend) |

### Importing into Postman

1. Open Postman → **Import**.
2. Select the `.json` file from `postman/`.
3. The collection variables (`gatewayUrl`, `testPassword`, etc.) are pre-set to `http://localhost:8080` and local dev credentials.
4. Run the collection with the **Collection Runner** (run in order — setup requests in folder `1 - Setup` must run first).

### Collection variables

| Variable | Default value | Description |
|---|---|---|
| `gatewayUrl` | `http://localhost:8080` | API Gateway base URL |
| `testPassword` | `Test@12345` | Password used for test accounts |
| `userToken` | _(set by login request)_ | Bearer token for USER role |
| `adminToken` | _(set by login request)_ | Bearer token for ADMIN role |

---

## Circuit breaker integration tests

`postman/Test-CircuitBreakers.ps1` is a PowerShell script that validates Resilience4j circuit breaker behaviour end-to-end. It requires all services to be running.

```powershell
cd postman
.\Test-CircuitBreakers.ps1
```

### What it covers

- Registers (or reuses) a dedicated test user and acquires a JWT.
- Warms up all circuit breakers to `CLOSED` state by sending successful requests.
- Stops individual downstream services via `docker stop` to trigger the circuit breaker.
- Verifies the breaker transitions through `CLOSED → OPEN` after exceeding the failure threshold.
- Sends requests while the breaker is `OPEN` and asserts the gateway returns a `503` fallback response.
- Restarts the stopped service and waits for the breaker to transition to `HALF_OPEN` and then back to `CLOSED`.
- Verifies normal operation resumes after recovery.

### Prerequisites

- Docker Desktop running
- All services healthy (`docker compose ps` should show all as `healthy`)
- PowerShell 5.1+ or PowerShell 7+

### Output

The script uses colour-coded output:

| Colour | Meaning |
|---|---|
| Green `[PASS]` | Assertion passed |
| Red `[FAIL]` | Assertion failed |
| Yellow `>>` | Step description |
| Grey `[INFO]` | Informational message |

---

## Gateway authentication tests

`api-gateway/src/test/java/.../GatewayAuthenticationContextTests.java` covers the JWT filter logic with a full Spring context:

- Valid USER and ADMIN JWTs are forwarded correctly.
- Missing / malformed / expired / wrong-signature tokens return 401 with the correct error message.
- Forged `X-Authenticated-*` headers are stripped and overwritten by the gateway.
- CORS preflight (OPTIONS) requests bypass authentication.
- Unknown routes return 404 with the correct error shape.
- Circuit breaker fallback returns 503.
