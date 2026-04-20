**Port:** 8000  
**Build:** `embedding-service/`  
**Language:** Python 3 / FastAPI  
**Model:** `sentence-transformers/all-mpnet-base-v2`

A lightweight Python sidecar that converts text into dense vector embeddings using a pre-trained BERT sentence-transformer model. It is called exclusively by the [recommendation-service](Recommendation-Service).

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Liveness check — returns `{ "status": "UP" }` |
| `POST` | `/embed` | Embed a text string and return a float vector |

### Embed — `POST /embed`

**Request:**
```json
{
  "text": "A handbook of agile software craftsmanship"
}
```

**Response `200 OK`:**
```json
{
  "embedding": [0.021, -0.134, 0.087, ...],
  "model_version": "sentence-transformers/all-mpnet-base-v2"
}
```

The embedding vector has 768 dimensions.

---

## Model

`all-mpnet-base-v2` is a general-purpose sentence embedding model that maps text to a 768-dimensional dense vector space. Semantically similar texts produce vectors with a high cosine similarity.

The model is downloaded from Hugging Face on first container startup (~400 MB). Subsequent starts reuse the cached model. This is why the embedding-service has a longer `start_period` in the Docker health check (60 s).

---

## Running outside Docker

```bash
cd embedding-service

# Create a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux

# Install dependencies
pip install -r requirements.txt

# Start the service
uvicorn app:app --host 0.0.0.0 --port 8000
```

---

## Dockerfile

The service is built from a standard Python base image. The model is downloaded at runtime (not baked into the image) to keep the image size manageable.

---

## Dependencies

```
fastapi
uvicorn
numpy
sentence-transformers
```

---

## Resilience

The recommendation-service wraps all calls to this service with a Resilience4j circuit breaker. If the embedding-service is down or slow, recommendation requests continue to work using collaborative filtering scores only (content score defaults to 0.0).
