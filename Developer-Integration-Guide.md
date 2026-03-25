This page explains how backend services and the frontend should interact with the API Gateway and `user-service`.

The current authentication flow works like this:

1. A user registers or logs in through `user-service`
2. `user-service` issues a signed JWT after successful login
3. The frontend stores that token
4. The frontend sends the token to the API Gateway on protected requests
5. The gateway validates the JWT
6. The gateway forwards trusted identity to downstream services
7. Each service applies its own authorization and business rules

Rule:

- the gateway proves who the user is
- each service decides what the user is allowed to do

## What Backend Services Need To Do

Backend services need to follow the same pattern.

### Expected backend behavior

- treat the gateway as the authentication boundary
- read forwarded identity headers on protected requests
- use the forwarded identity for authorization decisions
- enforce role-based access where needed
- return clear JSON error responses

### Things to avoid

- do not expect the frontend to send `X-Authenticated-*` headers directly
- do not expose sensitive user data in API responses
- do not assume every protected endpoint should be admin-only

## Frontend Responsibility

The frontend should:

- call the gateway base URL only
- never call backend services directly
- store the JWT after a successful login
- send `Authorization: Bearer <token>` on protected requests
- handle common auth-related responses properly

### Example protected request

```http
GET /api/users/me
Authorization: Bearer <token>
```

### Example update request

```http
PUT /api/users/me
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "email": "updated@elibrary.ie"
}
```

## Expected Error Handling

Teams should expect these common responses:

- `401 Unauthorized`
  - missing token
  - invalid token
  - expired token
  - inactive account
- `403 Forbidden`
  - user is authenticated but does not have permission
- `404 Not Found`
  - requested user or authenticated user record is missing
- `400 Bad Request`
  - validation failed
- `409 Conflict`
  - email already exists

## Local Testing (Postman)

When testing manually:

- log in first to get a JWT
- use the token on protected requests through the gateway
- test positive and negative cases

Useful checks:

- missing token should return `401`
- expired token should return `401`
- tampered token should return `401`
- non-admin access to admin-only endpoints should return `403`
- missing authenticated user should return `404`

## Deployment Assumption

The intended long-term deployment model is:

- frontend -> gateway -> internal services

That means:

- the gateway should be the public entry point
- backend services should not be directly exposed
- forwarded identity should only be trusted inside that boundary
