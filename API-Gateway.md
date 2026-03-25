## Purpose

The gateway is the main entry point to the backend.

It does the following:

- receive requests from the frontend
- allow public routes like login and register
- protect secured routes
- validate JWTs on protected requests
- forward trusted identity details to backend services

(It handles authentication checks on incoming requests and then the backend services handle authorisation and business logic)

## Current Gateway Responsibilities

For protected routes, the gateway now:

- checks for `Authorization: Bearer <token>`
- rejects missing tokens with `401 Unauthorized`
- rejects invalid or altered tokens with `401 Unauthorized`
- rejects expired tokens with `401 Unauthorized`
- validates the JWT signature
- validates the JWT issuer
- extracts the user identity from the token
- forwards trusted identity headers to downstream services

## Public vs Protected Routes

Public routes do not need a token.

Examples:

- `POST /api/auth/register`
- `POST /api/auth/login`

Protected routes do need a valid token.

Examples:

- `GET /api/users/me`
- `PUT /api/users/me`
- `GET /api/users`

## Forwarded Identity Headers

After the gateway validates a token, it forwards identity details to backend services using these headers:

- `X-Authenticated-User`
- `X-Authenticated-Role`
- `X-Authenticated-User-Id`

These headers are trusted only because they are expected to come from the gateway after validation.

**Frontend clients should never send these headers themselves.**

## Frontend Responsibility

The frontend should:

- call the gateway URL, not individual backend services directly
- store the JWT after login
- send the token in the `Authorization` header on protected requests

Example:

```http
GET /api/users/me
Authorization: Bearer <token>
```

If the token is missing, invalid, or expired, the gateway will return `401`.

## Backend Responsibilities

Other services should assume that:

- protected requests come through the gateway
- the gateway has already validated the JWT
- user identity is available through the forwarded headers

Each service owner should focus on:

- reading forwarded identity
- applying role checks
- enforcing business rules

## Expected Error Behavior

Common gateway-level responses:

- `401 Unauthorized`
  - missing token
  - invalid token
  - altered token
  - expired token

If the token is valid but the user is not allowed to perform the action, the service should return `403 Forbidden`.