# 30-Day Spring Boot Learning Plan

A complete, self-contained interactive learning guide for experienced Node.js/TypeScript developers transitioning to Spring Boot. No internet required after setup — everything runs locally in your browser.

## Who This Is For

- Full-stack developers with Node.js / TypeScript / PostgreSQL experience
- Developers preparing for Spring Boot interviews
- Engineers joining a Java team and needing to ramp up fast
- 90 minutes per day commitment

## What's Inside

31 HTML files — one main plan page and one detailed guide per day:

| File | Day | Topic |
|------|-----|-------|
| `spring-boot-30day-plan.html` | — | Main plan with progress tracking |
| `day1.html` | Day 1 | Java Refresher for JS Developers |
| `day2.html` | Day 2 | Spring Core: IoC & Dependency Injection |
| `day3.html` | Day 3 | Spring Boot Basics & Auto-Configuration |
| `day4.html` | Day 4 | REST API with Spring MVC |
| `day5.html` | Day 5 | Validation & Global Exception Handling |
| `day6.html` | Day 6 | Spring Data JPA Basics |
| `day7.html` | Day 7 | JPA Relationships & Custom Queries |
| `day8.html` | Day 8 | PostgreSQL & Transactions |
| `day9.html` | Day 9 | Database Migrations with Flyway |
| `day10.html` | Day 10 | Pagination, Specs & Projections |
| `day11.html` | Day 11 | Advanced Querying: QueryDSL & JOOQ |
| `day12.html` | Day 12 | Spring Security Fundamentals |
| `day13.html` | Day 13 | JWT Authentication |
| `day14.html` | Day 14 | RBAC & Method-Level Security |
| `day15.html` | Day 15 | OAuth2 & OpenID Connect |
| `day16.html` | Day 16 | Caching with Redis |
| `day17.html` | Day 17 | Actuator & Observability |
| `day18.html` | Day 18 | Async Processing & Scheduling |
| `day19.html` | Day 19 | Messaging: Kafka & RabbitMQ |
| `day20.html` | Day 20 | HTTP Clients & Resilience |
| `day21.html` | Day 21 | Testing in Spring Boot |
| `day22.html` | Day 22 | Microservices with Spring Cloud |
| `day23.html` | Day 23 | Resilience Patterns |
| `day24.html` | Day 24 | Docker & Containerization |
| `day25.html` | Day 25 | Performance Tuning & Best Practices |
| `day26.html` | Day 26 | Spring WebFlux (Reactive) |
| `day27.html` | Day 27 | API Design & OpenAPI Docs |
| `day28.html` | Day 28 | Spring Internals Deep Dive |
| `day29.html` | Day 29 | System Design with Spring Boot |
| `day30.html` | Day 30 | Capstone: Job Board API |

## How to Use

1. Open `spring-boot-30day-plan.html` in any modern browser (Chrome, Firefox, Safari, Edge)
2. Click any day card to open its detailed guide
3. Click the checkmark on a card to mark that day as complete — progress is saved automatically in localStorage
4. Each day page has **prev / next** navigation buttons

No server needed. No build step. No dependencies to install.

## Learning Path

```
Phase 1 — Foundation (Days 1–5)
  Java syntax for JS devs → IoC/DI → Auto-config → REST APIs → Validation

Phase 2 — Data Layer (Days 6–11)
  JPA/ORM → Relationships → PostgreSQL → Flyway → Pagination → QueryDSL

Phase 3 — Security & Auth (Days 12–15)
  Filter chain → JWT → RBAC → OAuth2/OIDC

Phase 4 — Advanced Features (Days 16–21)
  Redis Cache → Actuator → Async → Kafka → HTTP Clients → Testing

Phase 5 — Microservices & Production (Days 22–27)
  Spring Cloud → Resilience4j → Docker → Performance → WebFlux → OpenAPI

Phase 6 — Interview Prep & Capstone (Days 28–30)
  Spring Internals → System Design → Job Board API (capstone project)
```

## Features of Each Day Page

- **Node.js ↔ Spring Boot comparisons** — every concept mapped to what you already know
- **Syntax-highlighted code** — Java, YAML, SQL, Bash via Prism.js
- **Copy-to-clipboard** button on every code block
- **CSS-only diagrams** — architecture flows, lifecycle steps, comparison tables (no images)
- **Collapsible interview Q&A** — 5 real interview questions with detailed answers per day
- **Practice tasks** — 3 hands-on exercises per day (~90 min total)
- **Phase completion badges** — celebrate finishing each phase

## Node.js → Spring Boot Quick Reference

| Node.js / TypeScript | Spring Boot Equivalent |
|----------------------|------------------------|
| `express` / `fastify` | Spring MVC / WebFlux |
| `package.json` | `pom.xml` |
| `npm install` | `mvn install` |
| `.env` files | `application.yml` + Profiles |
| `passport.js` | Spring Security |
| `TypeORM` / `Prisma` | Spring Data JPA / Hibernate |
| `knex` / `pg` | JDBC / JOOQ |
| `jest` | JUnit 5 + Mockito |
| `axios` | WebClient / RestClient |
| `bull` (queue) | Spring Kafka / RabbitMQ |
| `node-cron` | `@Scheduled` |
| `express middleware` | Filters / Interceptors |
| `async/await` | `@Async` + CompletableFuture |
| `bcryptjs` | `BCryptPasswordEncoder` |
| `jsonwebtoken` | jjwt library |

## Capstone Project (Day 30)

Build a production-quality **Job Board REST API** covering:

- JWT authentication with refresh tokens
- Role-based access (EMPLOYER / JOB_SEEKER)
- Job CRUD with Flyway-managed schema
- Paginated + filtered job search (JPA Specifications)
- Redis caching on hot listings
- Kafka events on application submission
- Full test suite (unit + Testcontainers integration)
- Docker Compose stack (app + PostgreSQL + Redis + Kafka)
- OpenAPI / Swagger UI documentation

## Tools & Setup Needed

To follow along with the coding exercises:

- **JDK 21** — [Eclipse Temurin](https://adoptium.net/)
- **IntelliJ IDEA** (Community edition is free)
- **Maven 3.9+** (bundled with IntelliJ)
- **Docker Desktop** — for PostgreSQL, Redis, Kafka
- **Postman** or any REST client for testing APIs

## Progress Tracking

Progress is stored in your browser's `localStorage` under the key `springBootProgress`. It persists across browser sessions. To reset progress, open browser DevTools → Application → Local Storage → delete the `springBootProgress` key.

## Time Commitment

- **90 minutes per day**
- **30 days total** (~45 hours)
- Suggested pace: weekdays only = 6 weeks, every day = 1 month
