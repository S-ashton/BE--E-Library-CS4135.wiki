# API Gateway CORS

## What this does

CORS is handled in the `api-gateway`.

This means:

- the frontend calls the gateway
- the gateway decides if that frontend origin is allowed
- the other services do not need their own separate frontend CORS setup

This keeps things simpler and more consistent.

## Where it is configured

The CORS logic is in:

- `api-gateway/src/main/java/com/elibrary/api_gateway/config/GatewayConfig.java`

The allowed frontend origin is configured with:

```yaml
app:
  cors:
    allowed-origin: ${APP_FRONTEND_ORIGIN:http://localhost:3000}
```

This is in:

- `config-repo/api-gateway.yaml`
- `api-gateway/src/main/resources/application-local.yaml`
- `api-gateway/src/test/resources/application.yaml`

## How it works

The gateway currently:

- allows one frontend origin
- allows `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, and `OPTIONS`
- allows all headers
- supports preflight `OPTIONS` requests
- rejects disallowed origins with `403`

So if the frontend origin matches the configured one, the request is allowed.
If it does not match, the gateway blocks it.

## What the team needs to set

### Local development

If the frontend is running locally:

```env
APP_FRONTEND_ORIGIN=http://localhost:3000
```

### Hosted frontend

If the frontend is deployed somewhere else, change it to the real frontend URL:

```env
APP_FRONTEND_ORIGIN=https://your-frontend-domain.com
```

Important:

- include `http://` or `https://`
- do not include extra paths like `/login`

## Why we do it in the gateway

- one place controls browser access
- every service gets the same CORS behaviour
- frontend teammates only need to call the gateway

The intended flow is:

`Frontend -> API Gateway -> Backend Service`

## How to test it

### Allowed origin

```http
OPTIONS http://localhost:8080/api/books/test
Origin: http://localhost:3000
Access-Control-Request-Method: GET
```

Expected:

- `200 OK`
- `Access-Control-Allow-Origin: http://localhost:3000`

### Disallowed origin

```http
OPTIONS http://localhost:8080/api/books/test
Origin: http://badbad.com
Access-Control-Request-Method: GET
```

Expected:

- `403 Forbidden`