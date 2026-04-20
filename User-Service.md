**Port:** 8081  
**Build:** `user-service/`  
**Database:** PostgreSQL — `userdb`

Handles user registration, authentication, JWT issuance, refresh tokens, and profile management. This is the only service that issues JWTs.

---

## Domain model

### User

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | Auto-generated primary key |
| `email` | `String` | Unique, used as JWT subject |
| `password` | `String` | BCrypt hash — never returned in responses |
| `role` | `Role` | `USER`, `STAFF`, or `ADMIN` |
| `active` | `boolean` | Soft-delete flag |
| `createdAt` | `Instant` | Set on creation, never updated |

### Roles

| Role | Description |
|---|---|
| `USER` | Standard library member — can borrow, return, view own loans |
| `STAFF` | Library staff — can view all active loans |
| `ADMIN` | Full access — can manage users and roles |

### RefreshToken

Stored in the database and delivered as an `HttpOnly` cookie. Used to issue a new access token without requiring re-authentication.

---

## API endpoints

Base path: `/api/auth` (public) and `/api/users` (protected)

### Authentication (`/api/auth`)

| Method | Path | Auth required | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | No | Create a new account |
| `POST` | `/api/auth/login` | No | Authenticate and receive a JWT |
| `POST` | `/api/auth/refresh` | Cookie | Exchange a refresh token for a new access token |
| `POST` | `/api/auth/logout` | Cookie | Revoke the refresh token and clear the cookie |

#### Register — `POST /api/auth/register`

**Request body:**
```json
{
  "email": "user@elibrary.ie",
  "password": "Test@12345",
  "role": "USER"
}
```

**Responses:**
- `201 Created` — account created, returns `UserResponse`
- `400 Bad Request` — validation failed (invalid email, weak password, missing fields)
- `409 Conflict` — email already registered

#### Login — `POST /api/auth/login`

**Request body:**
```json
{
  "email": "user@elibrary.ie",
  "password": "Test@12345"
}
```

**Response `200 OK`:**
```json
{
  "token": "<jwt>",
  "expiresAt": "2026-04-20T13:00:00Z"
}
```

A `Set-Cookie: refreshToken=<value>; HttpOnly; Path=/api/auth/refresh` header is also set.

---

### User profile (`/api/users`) — JWT required

All endpoints below require a valid JWT. The gateway validates the token and injects identity headers; user-service reads those headers rather than re-parsing the token.

| Method | Path | Role | Description |
|---|---|---|---|
| `GET` | `/api/users/me` | Any | Get current user profile |
| `PUT` | `/api/users/me` | Any | Update email address |
| `PUT` | `/api/users/me/password` | Any | Change password |
| `DELETE` | `/api/users/me` | Any | Delete own account |
| `GET` | `/api/users` | ADMIN | List all users |
| `PUT` | `/api/users/{id}/role` | ADMIN | Change a user's role |
| `DELETE` | `/api/users/{id}` | ADMIN | Delete any account |

---

## JWT

- **Algorithm:** HMAC-SHA (HS256/HS512 depending on key length)
- **Claims:** `sub` (email), `role`, `userId`, `iss`, `iat`, `exp`
- **Default expiry:** 3600 seconds (1 hour), configurable via `APP_JWT_EXPIRATION_SECONDS`
- **Signing key:** `APP_JWT_SECRET` — must be at least 256 bits (32 characters)

The gateway and user-service share the same `APP_JWT_SECRET` and `APP_JWT_ISSUER` values.

---

## Events published

| Exchange | Routing key | Payload | Trigger |
|---|---|---|---|
| `user.events` | `user.deleted` | `{ userId }` | Account deleted |
| `user.events` | `user.email.updated` | `{ userId, newEmail }` | Email changed |

See [Messaging & Events](Messaging-and-Events) for consumer details.

---

## Configuration

| Variable | Default | Description |
|---|---|---|
| `APP_JWT_SECRET` | (long dev secret) | Signing key — must match gateway |
| `APP_JWT_ISSUER` | `elibrary-user-service` | JWT `iss` claim |
| `APP_JWT_EXPIRATION_SECONDS` | `3600` | Access token lifetime in seconds |
| `DB_USERNAME` | `elibrary` | PostgreSQL username |
| `DB_PASSWORD` | `elibrary-dev-password` | PostgreSQL password |
| `RABBITMQ_HOST` | `rabbitmq` | Broker hostname |
| `RABBITMQ_USERNAME` | `elibrary` | Broker username |
| `RABBITMQ_PASSWORD` | `elibrary-dev-password` | Broker password |
