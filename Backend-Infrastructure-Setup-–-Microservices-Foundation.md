# 1. Overview

This page documents the standardised backend infrastructure setup for the E-Library microservices architecture.

The system follows a **Microservices Architecture** where each bounded context is implemented as an independent Spring Boot service. To ensure consistency, prevent configuration conflicts, and support scalability, the backend includes:

- Spring Cloud Config Server (Centralised Configuration)
- Service Discovery (Eureka – to be added)
- API Gateway (to be added)
- Database-per-Service pattern
- Docker-based deployment (to be added)

This document defines the agreed conventions that all team members must follow.

---

# 2. Repository Structure

The backend repository is structured as follows:

```
BE--E-Library-CS4135/
│
├── config-server/
├── discovery-server/
├── api-gateway/
│
├── user-service/
├── book-service/
├── loan-service/
├── recommendation-service/
│
├── config-repo/
├── docker-compose.yml
└── README.md
```

Each service is an independent Spring Boot Maven project.

---

## 3. Standard Project Configuration (All Services)
Using https://start.spring.io/ 

All microservices must use the following baseline configuration:

| Setting | Value |
|----------|--------|
| Build Tool | Maven |
| Language | Java |
| Java Version | 21 |
| Spring Boot | 3.5.11 |
| Packaging | Jar |
| Configuration Format | YAML |
| Group | com.elibrary |

**Dependencies:**
- Spring Web
- Spring Data JPA
- Validation
- Spring Boot Actuator
- Eureka Discovery Client
- Config Client
- H2 Database (Temporary db for now)

Each service must use a unique artifact name:
- user-service
- book-service
- loan-service
- recommendation-service
- api-gateway
- discovery-server
- config-server

---

## 4. Centralised Configuration (Spring Cloud Config)

The system uses **Spring Cloud Config Server** to prevent configuration conflicts and eliminate hardcoded properties.

### 4.1 Config Server

The `config-server` runs on:

```
http://localhost:8888
```

It loads configuration files from:

```
config-repo/
```

### 4.2 Configuration Files

Inside `config-repo/`, each service has its own YAML file:

```
user-service.yml
book-service.yml
loan-service.yml
recommendation-service.yml
api-gateway.yml
```

Example:

```yaml
server:
  port: 8081

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/elibrary_user
```

Each service loads its configuration from the Config Server at startup using:

```yaml
spring:
  application:
    name: user-service
  config:
    import: optional:configserver:http://localhost:8888
```

4.3 Bootstrap Configuration (Mandatory for All Microservices)

All microservices must include a bootstrap.yaml file inside, it needs to be created:

```
src/main/resources/bootstrap.yaml
```
This file ensures that the service connects to the Spring Cloud Config Server during the bootstrap phase.

Example for user-service:
```
spring:
  application:
    name: user-service

  config:
    import: optional:configserver:http://localhost:8888
```

---

## 5. Port Allocation Strategy

To prevent conflicts, the following port strategy is enforced:

| Service | Port |
|----------|------|
| config-server | 8888 |
| discovery-server | 8761 |
| api-gateway | 8080 |
| user-service | 8081 |
| book-service | 8082 |
| loan-service | 8083 |
| recommendation-service | 8084 |

No team member may change ports without updating this document.

---

## 6. Database-per-Service Rule

Each microservice must use its own database:

| Service | Database Name |
|----------|----------------|
| user-service | elibrary_user |
| book-service | elibrary_book |
| loan-service | elibrary_loan |
| recommendation-service | elibrary_recommendation |

Sharing databases between services is not allowed.

---

## 7. Dependency Governance

All services must include:

- spring-boot-starter-web
- spring-boot-starter-data-jpa
- spring-boot-starter-validation
- spring-boot-starter-actuator
- spring-cloud-starter-config
- spring-cloud-starter-netflix-eureka-client (when discovery is added)

Additional dependencies must be justified within the service owner’s bounded context.

---

## 8. Startup Order

Services must be started in the following order:

1. config-server
2. discovery-server
3. individual microservices
4. api-gateway

Starting services out of order may cause configuration failures.

---

## 9. Git Standards

- `/target/` must not be committed.
- IDE folders (`.idea`, `.vscode`) must not be committed.
- Maven wrapper (`mvnw`, `.mvn`) must be committed.
- Each service may maintain its own `.gitignore`.

A root-level `.gitignore` is enforced for repository consistency.

---
