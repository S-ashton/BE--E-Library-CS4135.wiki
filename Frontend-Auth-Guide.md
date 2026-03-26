
Explains how the frontend should handle login, JWT access tokens, refresh tokens, and logout.

- The frontend logs in through the API Gateway.
- The backend returns an access token in the response body.
- The backend also sets a refresh token in an `HttpOnly` cookie.
- The frontend stores the access token.
- The frontend does **not** store the refresh token manually.
- When the access token expires, the frontend calls the refresh endpoint to get a new one.

## Important

There are **two tokens**:

### 1. Access Token

- This is the JWT.
- It is short-lived.
- The frontend sends it in:

```http
Authorization: Bearer <token>
```

### 2. Refresh Token

- This is used to get a new access token.
- It is stored in a secure `HttpOnly` cookie.
- Because it is `HttpOnly`, frontend JavaScript should not try to read it.

## Endpoints Frontend Uses

### Login

```http
POST /api/auth/login
```

Frontend sends:

```json
{
  "email": "user@elibrary.ie",
  "password": "Secure@123"
}
```

Backend returns:

```json
{
  "token": "jwt-access-token",
  "expiresAt": "2026-03-26T12:00:00Z"
}
```

Backend also sets a refresh-token cookie.

### Refresh

```http
POST /api/auth/refresh
```

The frontend does not send the refresh token manually in the body.
The browser sends the refresh-token cookie automatically if the request includes credentials.

Backend returns a new access token:

```json
{
  "token": "new-jwt-access-token",
  "expiresAt": "2026-03-26T13:00:00Z"
}
```

### Logout

```http
POST /api/auth/logout
```

This clears and invalidates the refresh token.

## What Frontend Stores

- `accessToken`
- `expiresAt`
- basic user info if needed for UI

For this project, `sessionStorage` is simplest option for the access token during development. We can update it later if needed to keep the access token only in memory. (may need to discuss this soon Alex)

The frontend should **not** store:

- refresh token in `localStorage`
- refresh token in `sessionStorage`
- refresh token in app state for manual reuse

## Frontend Flow

### On Login

1. Send login request to `/api/auth/login`
2. Use `credentials: "include"`
3. Save the returned access token
4. Save the expiry time
5. Call `GET /api/users/me` to load the user profile if needed

### On Protected Requests

Send:

```http
Authorization: Bearer <accessToken>
```

### When Token Expires

1. Call `POST /api/auth/refresh`
2. Use `credentials: "include"`
3. If refresh succeeds, replace the old access token
4. Retry the original request if needed

### If Refresh Fails

1. Clear frontend auth state
2. Redirect user to login

## Example of the Fetch Code

```javascript
async function login(email, password) {
  const response = await fetch("http://localhost:8080/api/auth/login", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    credentials: "include",
    body: JSON.stringify({ email, password })
  });

  const data = await response.json();

  sessionStorage.setItem("accessToken", data.token);
  sessionStorage.setItem("expiresAt", data.expiresAt);
}
```

```javascript
async function refreshAccessToken() {
  const response = await fetch("http://localhost:8080/api/auth/refresh", {
    method: "POST",
    credentials: "include"
  });

  if (!response.ok) {
    throw new Error("Refresh failed");
  }

  const data = await response.json();
  sessionStorage.setItem("accessToken", data.token);
  sessionStorage.setItem("expiresAt", data.expiresAt);
  return data.token;
}
```

```javascript
async function apiFetch(url, options = {}) {
  const token = sessionStorage.getItem("accessToken");

  const response = await fetch(url, {
    ...options,
    headers: {
      ...(options.headers || {}),
      Authorization: `Bearer ${token}`
    }
  });

  return response;
}
```

## Important to keep in mind

Frontend handles the **access token**.

Backend handles the **refresh token**.
