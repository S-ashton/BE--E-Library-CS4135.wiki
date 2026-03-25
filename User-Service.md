## Purpose

`user-service` owns user accounts and user profile data.

It is responsible for:

- registering users
- logging users in
- issuing signed JWTs
- returning profile data
- updating profile data
- enforcing user-related authorization rules

## How `user-service` works

The current login and protected-request flow works like this:

1. A user logs in through `POST /api/auth/login`
2. `user-service` creates and returns a signed JWT
3. The frontend sends that JWT to the gateway
4. The gateway validates the JWT
5. The gateway forwards trusted identity headers to `user-service`
6. `user-service` uses that identity to load the user and apply authorization rules

## Current Endpoints

Public endpoints:

- `POST /api/auth/register`
- `POST /api/auth/login`

Protected endpoints:

- `GET /api/users/me`
- `PUT /api/users/me`
- `GET /api/users`

## Current Endpoint Behavior

### `POST /api/auth/register`

Used to create a new account.

Important:

- invalid input should return validation errors
- duplicate emails should be rejected
- sensitive data such as passwords should not be returned in responses

### `POST /api/auth/login`

Used to authenticate a user and issue a JWT.

The issued token includes identity and role claims, is signed, and has an expiry time.

Tokens are not issued for inactive or invalid accounts.

### `GET /api/users/me`

Used by an authenticated user to retrieve their own profile.

Important:

- only authenticated users can access it
- users can only retrieve their own profile
- the response uses a DTO
- sensitive fields are excluded
- `404` is returned if the authenticated user is not found

### `PUT /api/users/me`

Used by an authenticated user to update their own profile.

Important:

- only authenticated users can access it
- users can only update their own profile
- only permitted fields can be updated
- email changes must still be valid and unique
- invalid updates should return clear validation errors
- the updated profile is returned through a DTO

### `GET /api/users`

This is an admin-only endpoint used for user management.

Important:

- `USER` and `STAFF` should not be allowed to access it
- non-admin access should return `403 Forbidden`

## Role Rules

Current role behavior:

- `GET /api/users/me` is allowed for `USER`, `STAFF`, and `ADMIN`
- `PUT /api/users/me` is allowed for `USER`, `STAFF`, and `ADMIN`
- `GET /api/users` is allowed for `ADMIN` only

## Sensitive Fields

Profile responses should not expose fields such as:

- password
- internal-only security data

Frontend code should use the DTO fields returned by the API, not assume hidden fields exist.

## Common Error Responses

`user-service` may return:

- `400 Bad Request`
  - invalid input such as a badly formatted email
- `401 Unauthorized`
  - inactive user or unauthenticated request
- `403 Forbidden`
  - authenticated user does not have the required role
- `404 Not Found`
  - authenticated user does not exist
- `409 Conflict`
  - duplicate email on register or update

## What frontend and backend should expect

- login and registration are handled by `user-service`
- profile DTOs exclude sensitive fields
- role checks are enforced consistently on user endpoints
- authenticated user identity is based on the gateway-forwarded context
