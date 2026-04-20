**Port:** 8082  
**Build:** `book-service/`  
**Database:** PostgreSQL — `bookdb`  
**Search:** Elasticsearch 8.17  
**Object storage:** MinIO

Manages the book catalogue. Books are stored in PostgreSQL for transactional consistency and mirrored to Elasticsearch for full-text search. Cover images are stored in MinIO.

---

## Domain model

### Book (title)

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | Auto-generated |
| `title` | `String` | Unique |
| `author` | `String` | — |
| `description` | `String` | Used for Elasticsearch search and ML embeddings |
| `yearPublished` | `int` | — |
| `genre` | `Genre` (enum) | — |
| `language` | `Languages` (enum) | — |
| `coverImageUrl` | `String` | Full URL to the MinIO-hosted image |
| `copiesAvailable` | `int` | Maintained automatically |

### BookCopy

Each physical/digital copy of a title has its own row:

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | Auto-generated |
| `book` | `Book` | FK to title |
| `status` | `Status` (enum) | `AVAILABLE`, `BORROWED`, `LOST`, `DAMAGED` |

### Enums

**Genre:** `FICTION`, `NON_FICTION`, `SCIENCE`, `HISTORY`, `BIOGRAPHY`, `TECHNOLOGY`, `ARTS`, `EDUCATION`, `OTHER`

**Languages:** `ENGLISH`, `IRISH`, `FRENCH`, `SPANISH`, `GERMAN`, `ITALIAN`, `OTHER`

**Status:** `AVAILABLE`, `BORROWED`, `LOST`, `DAMAGED`

---

## API endpoints

Base path: `/api/books`

| Method | Path | Auth | Role | Description |
|---|---|---|---|---|
| `POST` | `/api/books/addTitle` | Yes | ADMIN | Add a new title with an optional cover image (multipart) |
| `POST` | `/api/books/addCopy` | Yes | ADMIN | Add a new copy of an existing title |
| `PUT` | `/api/books/changeStatus` | Yes | STAFF / ADMIN | Change the status of a copy |
| `PUT` | `/api/books/{id}` | Yes | ADMIN | Update a title's details (replaces cover if provided) |
| `DELETE` | `/api/books/{id}` | Yes | ADMIN | Delete a title (blocked if active loans exist) |
| `GET` | `/api/books/{id}` | Yes | Any | Get title details by ID |
| `GET` | `/api/books/search` | Yes | Any | Full-text search by keyword, genre, year, language |
| `GET` | `/api/books/titlesByIds` | Yes | Any | Batch fetch titles by a list of IDs |
| `GET` | `/api/books/getAvailableCopy` | Yes | Any | Find an available copy of a title |
| `GET` | `/api/books/countCopies` | Yes | Any | Count copies of a title (optionally filtered by status) |

### Search — `GET /api/books/search`

All parameters are optional:

| Parameter | Type | Description |
|---|---|---|
| `keyword` | `String` | Full-text search across title, author, description |
| `genre` | `Genre` | Filter by genre enum value |
| `year` | `int` | Filter by publication year (0 = no filter) |
| `language` | `Languages` | Filter by language enum value |

Search is backed by Elasticsearch. Results are returned in relevance order.

### Add title — `POST /api/books/addTitle`

Accepts `multipart/form-data`. The cover image field is optional.

```
title        = "Clean Code"
author       = "Robert C. Martin"
description  = "A handbook of agile software craftsmanship"
yearPublished= 2008
genre        = TECHNOLOGY
language     = ENGLISH
coverImage   = <file>          (optional)
```

---

## Cover image storage (MinIO)

When a title is created or updated with a cover image:
1. The image is uploaded to MinIO bucket `book-covers` (configurable via `MINIO_BUCKET`).
2. The public URL is stored on the `Book` entity as `coverImageUrl`.

In local development the public URL is `http://localhost:9000` (set by `docker-compose.override.yaml`). In production it resolves through Traefik as `https://<DOMAIN>/storage`.

---

## Elasticsearch indexing

The `Book` entity is annotated with `@Document(indexName = "books")`. On save, Spring Data Elasticsearch automatically indexes the document. The search endpoint queries the index with a multi-field match query.

---

## Events published

| Exchange | Routing key | Payload | Trigger |
|---|---|---|---|
| `book.events` | `book.added` | `{ bookId, title, description }` | New title added |
| `book.events` | `book.deleted` | `{ bookId }` | Title deleted |

## Events consumed

| Exchange | Queue | Routing key | Action |
|---|---|---|---|
| `loan.events` | `book-service.loan.borrowed` | `loan.borrowed` | Decrements `copiesAvailable` |
| `loan.events` | `book-service.loan.returned` | `loan.returned` | Increments `copiesAvailable` |

See [Messaging & Events](Messaging-and-Events) for details.

---

## Configuration

| Variable | Default | Description |
|---|---|---|
| `DB_USERNAME` | `elibrary` | PostgreSQL username |
| `DB_PASSWORD` | `elibrary-dev-password` | PostgreSQL password |
| `MINIO_ENDPOINT` | `http://minio:9000` | MinIO API endpoint |
| `MINIO_PUBLIC_URL` | `http://minio:9000` | Public base URL for cover image URLs |
| `MINIO_ACCESS_KEY` | `elibrary` | MinIO access key |
| `MINIO_SECRET_KEY` | `elibrary-dev-password` | MinIO secret key |
| `MINIO_BUCKET` | `book-covers` | Bucket name for cover images |
| `SPRING_ELASTICSEARCH_URIS` | `http://elasticsearch:9200` | Elasticsearch connection |
| `RABBITMQ_HOST` | `rabbitmq` | Broker hostname |
| `RABBITMQ_USERNAME` | `elibrary` | Broker username |
| `RABBITMQ_PASSWORD` | `elibrary-dev-password` | Broker password |
