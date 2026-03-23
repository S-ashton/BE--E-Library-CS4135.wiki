The `api-gateway` is the main entry point to the backend.

Instead of the frontend calling each microservice directly, it should call the gateway first.
The gateway then forwards the request to the correct service.

The main flow is:

`Frontend -> API Gateway -> Backend Service`

## Why we have it

The gateway helps keep the system organised because it:

- gives the frontend one backend URL to call
- routes requests to the correct microservice
- handles shared concerns like CORS in one place
- helps keep services separate from each other

## Current routes

Right now the gateway routes these paths:

- `/api/v1/auth/**` and `/api/users/**` -> `user-service`
- `/api/books/**` -> `book-service`
- `/api/loans/**` -> `loan-service`
- `/api/recommendations/**` -> `recommendation-service`

These routes are configured in:

- `config-repo/api-gateway.yaml`

## How routing works

The gateway uses service names like:

- `lb://user-service`
- `lb://book-service`
- `lb://loan-service`
- `lb://recommendation-service`

This means it works with service discovery rather than hardcoding service URLs in deployed config.

- the gateway receives the request
- checks the request path
- matches it to a route
- forwards it to the correct service

If the path does not match a configured route, the gateway returns `404`.

## CORS

CORS is handled centrally in the gateway.

That means:

- the frontend origin is checked here
- preflight `OPTIONS` requests are handled here
- other services do not need separate frontend CORS setup for normal browser traffic

The allowed frontend origin is controlled by:

```env
APP_FRONTEND_ORIGIN
```

There is a separate short guide for that in:

- `API-GATEWAY-CORS-GUIDE.md`

## Local development

The gateway runs on:

```text
http://localhost:8080
```

Useful local endpoints:

- health: `http://localhost:8080/actuator/health`
- routes: `http://localhost:8080/actuator/gateway/routes`
- swagger UI: `http://localhost:8080/swagger-ui.html`

## What frontend should do

Frontend should call the gateway, not internal services directly.

Examples:

- `POST /api/v1/auth/login`
- `POST /api/v1/auth/register`
- `GET /api/books/...`
- `GET /api/recommendations/...`

This keeps the frontend simpler.

## How to test it

A few useful checks:

### Health

```text
GET http://localhost:8080/actuator/health
```

Expected:

- `200 OK`

### Invalid route

```text
GET http://localhost:8080/api/unknown/test
```

Expected:

- `404 Not Found`

### Auth through gateway

```text
POST http://localhost:8080/api/v1/auth/login
```

Expected:

- forwarded to `user-service`
