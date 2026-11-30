# Java Backend Developer

**Java 21 · Spring Boot · Spring Security · REST APIs · PostgreSQL · Redis**

I build backend-focused projects with an emphasis on secure API design, relational data modeling, transaction management, authorization, automated testing and CI/CD.

## Featured projects

### 1. E-commerce Backend API

[![CI](https://github.com/sardorofical1234-prog/ecommerce-backend-api/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/sardorofical1234-prog/ecommerce-backend-api/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-orange)
![Spring Boot 4.1.3](https://img.shields.io/badge/Spring_Boot-4.1.3-brightgreen)
![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17-blue)
![Redis 7](https://img.shields.io/badge/Redis-7-red)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED)

A modular-monolith e-commerce REST API focused on transactional correctness, inventory consistency and reliable request handling.

**What it demonstrates**
- Stateless JWT authentication, BCrypt password hashing and CUSTOMER / ADMIN authorization.
- Product catalogue, customer cart, order history and order cancellation.
- Atomic checkout: server-side price calculation, pessimistic row locking, inventory reservation and rollback safety.
- Idempotent checkout and payment attempts, immutable order-item snapshots and inventory movement audit records.
- Redis Lua-based shared rate limiting, request correlation IDs, structured JSON logs and secured Prometheus metrics.
- JUnit 5, Mockito, PostgreSQL / Redis Testcontainers and Docker Compose HTTP smoke tests.

**Tech stack:** Java 21, Spring Boot 4.1.3, Spring Security, Spring Data JPA, PostgreSQL 17, Flyway, Redis 7, Caffeine, Springdoc OpenAPI, JUnit 5, Mockito, Testcontainers, Docker Compose, Prometheus, Grafana and GitHub Actions.

**Verification:** 37 automated tests pass; the release workflow also builds and publishes the tested container image to GHCR.

**Project links**
- [Source code](https://github.com/sardorofical1234-prog/ecommerce-backend-api)
- [v1.0.0 release](https://github.com/sardorofical1234-prog/ecommerce-backend-api/releases/tag/v1.0.0)
- [Architecture and checkout sequence](https://github.com/sardorofical1234-prog/ecommerce-backend-api/blob/main/docs/architecture.md)
- [Database ER diagram](https://github.com/sardorofical1234-prog/ecommerce-backend-api/blob/main/docs/data-model.md)
- [Postman collection and setup](https://github.com/sardorofical1234-prog/ecommerce-backend-api/tree/main/postman)

Payment processing is simulated. The API does not collect card details or process real payments.

### 2. Task Management API

[![Java CI](https://github.com/sardorofical1234-prog/task-management-api/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/sardorofical1234-prog/task-management-api/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-orange)
![Spring Boot 3.5.16](https://img.shields.io/badge/Spring_Boot-3.5.16-brightgreen)
![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17-blue)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED)
![Newman](https://img.shields.io/badge/API_tests-Newman-FF6C37)

A REST API for personal task management and project collaboration, with resource-level authorization and a complete local API demo.

**What it demonstrates**
- User registration, JWT authentication, BCrypt password hashing and USER / ADMIN roles.
- Task CRUD with pagination, sorting, status filtering and title search.
- Project creation, owner-controlled membership, task assignment and comments.
- Ownership- and membership-based access checks at the service layer.
- PostgreSQL persistence with versioned Flyway migrations.
- JUnit 5, PostgreSQL Testcontainers, Docker Compose and Newman API tests in GitHub Actions.

**Tech stack:** Java 21, Spring Boot 3.5.16, Spring Web, Spring Data JPA, Spring Security, OAuth2 Resource Server JWT, PostgreSQL 17, Flyway, Springdoc OpenAPI, JUnit 5, Mockito, Testcontainers, Docker Compose, GitHub Actions and Newman.

**Verification:** 18 Java unit / integration tests and a 10-request Newman API collection with 10 assertions are included in the CI pipeline.

**Project links**
- [Source code](https://github.com/sardorofical1234-prog/task-management-api)
- [Architecture and database model](https://github.com/sardorofical1234-prog/task-management-api/blob/main/docs/architecture.md)
- [Portfolio and interview guide](https://github.com/sardorofical1234-prog/task-management-api/blob/main/docs/portfolio-guide.md)
- [Postman collection and local demo](https://github.com/sardorofical1234-prog/task-management-api/tree/main/postman)

## Engineering focus

- Java and Spring Boot backend development
- Secure REST API design, JWT authentication and resource-level authorization
- PostgreSQL data modeling, transactions, locking and Flyway migrations
- Unit, integration and HTTP-level API testing
- Docker-based local development and GitHub Actions CI

Both projects are designed for free local execution with Docker Compose. No paid hosting, cloud account or external payment service is required to run or demonstrate them.
