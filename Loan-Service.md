**Port:** 8083  
**Build:** `loan-service/`  
**Database:** PostgreSQL — `loandb`

Manages the full borrow/return lifecycle. Tracks loan status, calculates overdue fines, schedules email reminders, and notifies downstream services via RabbitMQ.

---

## Domain model

### Loan

| Field | Type | Notes |
|---|---|---|
| `id` | `UUID` | Auto-generated |
| `userId` | `Long` | From the JWT (injected by gateway) |
| `bookId` | `Long` | Title ID from book-service |
| `copyId` | `Long` | Specific copy ID from book-service |
| `borrowDate` | `LocalDateTime` | Set on creation |
| `dueDate` | `LocalDateTime` | Set on creation (configurable loan period) |
| `returnDate` | `LocalDateTime` | Null until returned |
| `status` | `LoanStatus` | `ACTIVE`, `RETURNED`, `OVERDUE` |
| `fineAmount` | `BigDecimal` | Calculated on return if overdue |
| `userEmail` | `String` | Stored for email notifications |

### LoanStatus

| Value | Meaning |
|---|---|
| `ACTIVE` | Currently borrowed |
| `OVERDUE` | Past due date, not yet returned |
| `RETURNED` | Returned |

### NotificationTask / NotificationType

Scheduled notification tasks are stored in the database and processed every 60 seconds:

| Type | When sent |
|---|---|
| `DUE_DATE_REMINDER` | Before the due date |
| `OVERDUE_ALERT` | When a loan becomes overdue |

---

## API endpoints

Base path: `/api/loans`

| Method | Path | Auth | Role | Description |
|---|---|---|---|---|
| `POST` | `/api/loans` | Yes | Any | Borrow a book |
| `POST` | `/api/loans/{id}/return` | Yes | Any | Return a book |
| `GET` | `/api/loans/history` | Yes | Any | Get loan history for the authenticated user |
| `GET` | `/api/loans/active` | Yes | STAFF / ADMIN | Get all currently active loans |
| `GET` | `/api/loans/has-active-by-book` | Internal | — | Check if a book has active loans (used by book-service before deletion) |

### Borrow — `POST /api/loans`

```json
{
  "bookId": 42
}
```

The service calls **book-service** to find an available copy, then creates the loan. The Authorization header is forwarded to book-service for internal calls.

**Responses:**
- `201 Created` — loan created, returns `LoanDTO`
- `400 Bad Request` — invalid request
- `401 Unauthorized` — missing identity
- `409 Conflict` — no available copy, or user already has an active loan for this title

### Return — `POST /api/loans/{id}/return`

Marks the loan as `RETURNED`. If the return date is after the due date, a fine is calculated and stored on the loan.

**Responses:**
- `200 OK` — returns updated `LoanDTO` with `fineAmount`
- `404 Not Found` — loan not found
- `409 Conflict` — loan already returned

---

## Schedulers

Two `@Scheduled` tasks run every **60 seconds**:

### `LoanOverdueScheduler`
Scans all `ACTIVE` loans whose `dueDate` has passed and transitions them to `OVERDUE`. Also creates `OVERDUE_ALERT` notification tasks.

### `NotificationScheduler`
Processes pending `NotificationTask` records and sends emails via SendGrid. On success the task is marked as sent. Tasks that fail remain pending for retry on the next tick.

---

## Email notifications (SendGrid)

Email sending is **optional**. If `SENDGRID_API_KEY` and `SENDGRID_FROM_EMAIL` are not set, the service starts normally but will not send emails.

| Email type | Trigger |
|---|---|
| Borrow confirmation | Immediately when a loan is created (async) |
| Due date reminder | `DUE_DATE_REMINDER` task processed by scheduler |
| Overdue alert | `OVERDUE_ALERT` task processed by scheduler |

To enable emails, set in your `.env`:
```env
SENDGRID_API_KEY=SG.xxxx
SENDGRID_FROM_EMAIL=noreply@yourdomain.com
SENDGRID_FROM_NAME=E-Library
```

---

## Internal HTTP calls

Loan-service calls other services directly over HTTP (not via the gateway):

| Call | Purpose |
|---|---|
| `GET book-service/api/books/getAvailableCopy?bookId=…` | Find a copy to borrow |
| `GET book-service/api/books/has-active-by-book?bookId=…` | Checked internally, not via this service |

The `Authorization` header from the original client request is forwarded on these calls.

---

## Circuit breakers (Resilience4j)

The loan-service has a circuit breaker instance for `book-service`:

| Setting | Value |
|---|---|
| Sliding window | 10 (COUNT_BASED) |
| Failure threshold | 50% |
| Open state wait | 30 s |
| Half-open probes | 3 |

`BookUnavailableException` and `LoanNotFoundException` are excluded from failure counting.

---

## Events published

| Exchange | Routing key | Payload | Trigger |
|---|---|---|---|
| `loan.events` | `loan.borrowed` | `{ loanId, bookId, copyId, userId }` | Loan created |
| `loan.events` | `loan.returned` | `{ loanId, bookId, copyId }` | Loan returned |

## Events consumed

| Exchange | Queue | Routing key | Action |
|---|---|---|---|
| `user.events` | `loan-service.user-deleted` | `user.deleted` | Marks user's loans as orphaned / anonymises data |
| `user.events` | `loan-service.user-email-updated` | `user.email.updated` | Updates cached email for notifications |

---

## Configuration

| Variable | Default | Description |
|---|---|---|
| `DB_USERNAME` | `elibrary` | PostgreSQL username |
| `DB_PASSWORD` | `elibrary-dev-password` | PostgreSQL password |
| `RABBITMQ_HOST` | `rabbitmq` | Broker hostname |
| `RABBITMQ_USERNAME` | `elibrary` | Broker username |
| `RABBITMQ_PASSWORD` | `elibrary-dev-password` | Broker password |
| `SERVICES_BOOK_BASE_URL` | `http://book-service:8082` | Book-service base URL for internal calls |
| `SERVICES_GATEWAY_BASE_URL` | `http://api-gateway:8080` | Gateway base URL |
| `SENDGRID_API_KEY` | _(empty)_ | Optional — enables email sending |
| `SENDGRID_FROM_EMAIL` | _(empty)_ | Sender email address |
| `SENDGRID_FROM_NAME` | `E-Library` | Sender display name |
