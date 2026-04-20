**Port:** 8084  
**Build:** `recommendation-service/`  
**Storage:** JSON files (`data/books.json`, `data/loans.json`)

Generates personalised book recommendations using a **hybrid scoring model** that combines content-based filtering (semantic similarity via sentence embeddings) with collaborative filtering (user borrow patterns).

---

## Algorithm overview

For a given user the engine:

1. Loads the full book catalogue from `data/books.json`.
2. Loads all loan records from `data/loans.json`.
3. Excludes books the user has already borrowed.
4. **If the user has no borrow history** → returns a popularity fallback (most-borrowed books).
5. Builds a **user embedding** by averaging the sentence embeddings of all books the user has previously borrowed.
6. Computes a **collaborative filtering score** for each candidate book using item-based similarity across all users' borrow histories.
7. Scores each candidate with a **hybrid formula:**

```
hybridScore = α × contentScore + (1 − α) × cfScore
```

Where:
- `contentScore` = cosine similarity between the user embedding and the book's description embedding
- `cfScore` = collaborative filtering score
- `α = 0.7` (content-based weighted more heavily)

8. Returns the top-N candidates sorted by hybrid score descending.

### Embedding cache

Book embeddings are lazily computed and cached in memory (`BookEmbeddingCache`). When a new book is added (via the `book.added` RabbitMQ event), its embedding is pre-computed and added to the cache.

---

## API endpoints

Base path: `/api/recommendations`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/recommendations` | Yes | Get personalised recommendations for the authenticated user |

### Get recommendations — `GET /api/recommendations`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `limit` | `int` | `5` | Maximum number of recommendations to return |

The user identity is read from the `X-Authenticated-User-Id` header (injected by the gateway).

**Response `200 OK`:**
```json
[
  { "bookId": 12, "score": 0.91 },
  { "bookId": 7,  "score": 0.88 },
  { "bookId": 3,  "score": 0.84 }
]
```

---

## Data files

The service maintains two JSON files in `data/`:

### `data/books.json`

Populated and updated via RabbitMQ events from book-service:

```json
[
  { "id": 1, "title": "Clean Code", "description": "A handbook of agile software craftsmanship" },
  ...
]
```

### `data/loans.json`

Populated and updated via RabbitMQ events from loan-service:

```json
{
  "42": ["1", "5", "12"],
  "99": ["3", "7"]
}
```

Keys are user IDs; values are arrays of borrowed book IDs.

---

## Events consumed

| Exchange | Queue | Routing key | Action |
|---|---|---|---|
| `loan.events` | `recommendation.loan.borrowed` | `loan.borrowed` | Adds the book to the user's loan history in `data/loans.json` |
| `book.events` | `recommendation.book.added` | `book.added` | Adds the book to `data/books.json` and pre-computes its embedding |
| `book.events` | `recommendation.book.deleted` | `book.deleted` | Removes the book from `data/books.json` and the embedding cache |

---

## Embedding service dependency

The recommendation-service calls the [embedding-service](Embedding-Service) HTTP API to obtain sentence embeddings:

```
POST http://embedding-service:8000/embed
{ "text": "A handbook of agile software craftsmanship" }
```

If the embedding-service is unavailable, the service gracefully falls back: books without a cached embedding receive a `contentScore` of `0.0` and ranking is driven entirely by the collaborative filtering score.

The circuit breaker for `embedding-service`:

| Setting | Value |
|---|---|
| Sliding window | 5 (COUNT_BASED) |
| Failure threshold | 60% |
| Open state wait | 20 s |
| Half-open probes | 2 |

---

## Configuration

| Variable | Default | Description |
|---|---|---|
| `RABBITMQ_USERNAME` | `elibrary` | Broker username |
| `RABBITMQ_PASSWORD` | `elibrary-dev-password` | Broker password |
| `SPRING_RABBITMQ_HOST` | `rabbitmq` | Broker hostname |
| `EMBEDDING_SERVICE_URL` | `http://embedding-service:8000` | Embedding sidecar URL |
| `EUREKA_DEFAULT_ZONE` | — | Eureka registry URL |
