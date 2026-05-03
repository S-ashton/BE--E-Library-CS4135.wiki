All inter-service messaging uses **RabbitMQ** with topic exchanges and durable queues. Events are published by one service and consumed independently by one or more other services, keeping them loosely coupled.

---

## Broker access

| Setting | Default |
|---|---|
| Host | `rabbitmq` (Docker) / `localhost` (local profile) |
| Port | `5672` |
| Management UI | http://localhost:15672 |
| Username | `elibrary` (dev default) |
| Password | `elibrary-dev-password` (dev default) |

---

## Exchanges and routing keys

### `loan.events`

Published by **loan-service**.

| Routing key | Publisher | Payload fields | Consumers |
|---|---|---|---|
| `loan.borrowed` | loan-service | `loanId`, `bookId`, `copyId`, `userId` | book-service, recommendation-service |
| `loan.returned` | loan-service | `loanId`, `bookId`, `copyId` | book-service |

### `book.events`

Published by **book-service**.

| Routing key | Publisher | Payload fields | Consumers |
|---|---|---|---|
| `book.added` | book-service | `bookId`, `title`, `description` | recommendation-service |
| `book.deleted` | book-service | `bookId` | recommendation-service |

### `user.events`

Published by **user-service**.

| Routing key | Publisher | Payload fields | Consumers |
|---|---|---|---|
| `user.deleted` | user-service | `userId` | loan-service |
| `user.email.updated` | user-service | `userId`, `newEmail` | loan-service |

---

## Queue bindings

Each consumer has its own dedicated queue bound to the exchange with the relevant routing key. This ensures events are not lost if a consumer is temporarily offline.

| Queue name | Exchange | Routing key | Consumer |
|---|---|---|---|
| `book-service.loan.borrowed` | `loan.events` | `loan.borrowed` | book-service — decrements `copiesAvailable` |
| `book-service.loan.returned` | `loan.events` | `loan.returned` | book-service — increments `copiesAvailable` |
| `recommendation.loan.borrowed` | `loan.events` | `loan.borrowed` | recommendation-service — updates `data/loans.json` |
| `recommendation.book.added` | `book.events` | `book.added` | recommendation-service — updates `data/books.json` + embedding cache |
| `recommendation.book.deleted` | `book.events` | `book.deleted` | recommendation-service — removes from `data/books.json` + cache |
| `loan-service.user-deleted` | `user.events` | `user.deleted` | loan-service — anonymises user data on loans |
| `loan-service.user-email-updated` | `user.events` | `user.email.updated` | loan-service — updates cached email for notifications |

---

## Event flow diagrams

### Borrow flow

```mermaid
flowchart LR
    client[Client] --> gateway[api-gateway]
    gateway --> loan[loan-service]

    loan -->|HTTP getAvailableCopy| book[book-service]
    loan -->|Creates loan in DB| db[(DB)]
    loan -->|Publishes loan.borrowed| event[loan.borrowed]

    event --> book_update[book-service decrements copies]
    event --> rec_update[recommendation-service updates loans.json]

```

### Book deletion flow

```mermaid
flowchart LR
    admin[Admin] --> gateway[api-gateway]
    gateway --> book[book-service]

    book -->|HTTP has-active-by-book| loan[loan-service]
    loan --> reject[Reject if active loans exist]

    book -->|Deletes from DB and Elasticsearch| storage[DB and Elasticsearch]
    book -->|Publishes book.deleted| event[book.deleted]

    event --> rec[recommendation-service removes from books.json and cache]

```

---

## Delivery guarantees

- All queues and exchanges are **durable** — survive broker restarts.
- Messages are acknowledged after successful processing.
- Failed messages are retried on the next poll / consumer restart (no dead-letter queue currently configured).
