A microservices-based digital library system built with Spring Boot and Spring Cloud. Students and staff can browse, borrow, and manage books and academic resources through a single API Gateway entry point.

---

## Services at a glance

| Service | Language / Framework | Responsibility | Port |
|---|---|---|---|
| [api-gateway](API-Gateway) | Java 21 / Spring Cloud Gateway | JWT auth filter, routing, CORS, circuit breakers | 8080 |
| [user-service](User-Service) | Java 21 / Spring Boot | Registration, login, JWT issuance, profile management | 8081 |
| [book-service](Book-Service) | Java 21 / Spring Boot | Book catalogue, cover images (MinIO), full-text search (Elasticsearch) | 8082 |
| [loan-service](Loan-Service) | Java 21 / Spring Boot | Borrow/return workflow, overdue fines, email notifications (SendGrid) | 8083 |
| [recommendation-service](Recommendation-Service) | Java 21 / Spring Boot | Hybrid ML recommendations (content-based + collaborative filtering) | 8084 |
| [embedding-service](Embedding-Service) | Python 3 / FastAPI | Sentence-embedding sidecar (`all-mpnet-base-v2`) | 8000 |
| config-server | Java 21 / Spring Cloud Config | Centralised configuration from `config-repo/` | 8888 |
| discovery-server | Java 21 / Spring Cloud Netflix Eureka | Service registry | 8761 |

Infrastructure: **PostgreSQL 16**, **Elasticsearch 8.17**, **RabbitMQ 3**, **MinIO**.

---

## Wiki pages

| Page | What it covers |
|---|---|
| [Requirements](Requirements) | All non-functional and functional requirments for the system |
| [Getting Started](Getting-Started) | Prerequisites, cloning, first run, useful URLs |
| [Architecture](Architecture) | Network topology, request flow, design patterns |
| [API Gateway](API-Gateway) | JWT filter, CORS, circuit breakers, public routes |
| [User Service](User-Service) | Auth endpoints, roles, JWT, refresh tokens |
| [Book Service](Book-Service) | Catalogue endpoints, search, MinIO cover images |
| [Loan Service](Loan-Service) | Borrow/return, fines, scheduled notifications |
| [Recommendation Service](Recommendation-Service) | Hybrid scoring algorithm, messaging integration |
| [Embedding Service](Embedding-Service) | FastAPI sentence embeddings, Docker usage |
| [Configuration & Environment Variables](Configuration-&-Environment-Variables) | All env vars, config-repo YAML files, local vs production |
| [Network Security & Gateway Boundary](Network-Security-&-Gateway-Boundary) | Three-network topology, attack surface, why only the gateway is exposed |
| [Messaging & Events](Messaging-&-Events) | RabbitMQ exchanges, queues, event contracts |
| [Testing](Testing) | Postman collections, unit tests, circuit-breaker scripts |
| [Troubleshooting](Troubleshooting) | Common startup failures, 401/503 errors, data issues, health checks |

---

## Quick start

```bash
git clone <repo-url>
cd BE--E-Library-CS4135
docker compose up --build -d
```

No `.env` file required — all variables have development defaults. See [Getting Started](Getting-Started) for full details.
