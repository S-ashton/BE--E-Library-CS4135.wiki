The frontend should run locally and talk to the backend through the API Gateway.

Do not call individual backend services directly from the frontend.

**Make sure to add the .env file to the root of the backend repo**

## Run The Backend

From the root of the backend repo:

```bash
docker compose up --build
```

Make sure Docker Desktop is running first.

This starts the backend services locally, including the API Gateway.

## Backend URL To Use

The frontend should use the gateway as its API base URL:

```text
http://localhost:8080
```

Examples:

- `http://localhost:8080/api/auth/login`
- `http://localhost:8080/api/users/me`

Do not use other service:

- `http://localhost:8081`
- `http://localhost:8082`
- `http://localhost:8083`

**Those are internal service ports for local development, not the frontend entry point.**

## Frontend Port

The frontend should run on port 3000 for now until it is hosted.

- `http://localhost:3000`

If you need to change the port number just for testing and don't want to reconfigure your port go to the following files and change the URL:

``allowed-origin: ${APP_FRONTEND_ORIGIN:http://localhost:3000}``

- C:\Repository\BE--E-Library-CS4135\api-gateway\src\main\resources\application-local.yaml
- C:\Repository\BE--E-Library-CS4135\config-repo\api-gateway.yaml


## CORS

CORS controls which frontend origins the browser is allowed to call. CORS is handled at the API Gateway.

That means the gateway must allow the frontend origin you are using locally.

Example:

- frontend runs on `http://localhost:3000`
- gateway must allow `http://localhost:3000`

If the frontend runs on a different port, such as `5173`, the allowed origin must match that instead.

## Environment Variable To Check

The backend uses this value for the allowed frontend origin:

```text
APP_FRONTEND_ORIGIN
```

Example:

```text
APP_FRONTEND_ORIGIN=http://localhost:3000
```

## Using OpenAPI To View Endpoints

Currently only user-service has endpoints to hit. You can see all of the endpoints, request bodies, and response shapes DTOs in Swagger UI page:
http://localhost:8081/swagger-ui/index.html

**Only use this to see the endpoints for user-service for now (these will be centralised later) go through the Gateway to make the requests.**


## Checklist

- start Docker Desktop
- run `docker compose up --build` in the backend repo
- make sure the gateway is running on `http://localhost:8080`
- make sure the frontend uses `http://localhost:8080` as its API base URL
- make sure `APP_FRONTEND_ORIGIN` matches the frontend local URL

