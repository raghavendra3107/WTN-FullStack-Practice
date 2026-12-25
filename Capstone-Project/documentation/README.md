# Capstone Project — Documentation & Submission Index

**Student:** Raghavendra  
**Project:** End-to-End Student Management Full-Stack Microservices Application  

## Folder Structure (Matching PDF Page 16)
- `frontend/` — React 18 + Vite UI (Login, JWT Storage, Role-Based Dashboard, Students, Courses, Marks, Notifications)
- `student-service/` — Spring Boot 3.3.1 + Spring Security + HS256 JWT + RBAC (`ADMIN`, `FACULTY`, `STUDENT`) + JPA/H2
- `course-service/` — Course microservice reference (see `../../Day-09-Eureka-Spring-Cloud/course-service/`)
- `marks-service/` — Marks microservice reference (see `../../Day-09-Eureka-Spring-Cloud/marks-service/`)
- `api-gateway/` — Spring Cloud Gateway reference (see `../../Day-10-Spring-Cloud-Gateway/`)
- `eureka-server/` — Eureka Server reference (see `../../Day-09-Eureka-Spring-Cloud/eureka-server/`)
- `database/` — `capstone_mysql_schema.sql`
- `documentation/` — Architecture, RBAC matrix, Demo accounts, GenAI usage notes
- `screenshots/` — Live JWT RBAC API test results + Login UI + Dashboard UI + Architecture diagram

## Demo Credentials (RBAC Verification)
| Username | Password | Role | Permissions |
|---|---|---|---|
| `raghavendra` | `admin123` | `ADMIN` | Full Read/Write/Delete Students, Courses, Marks |
| `faculty` | `faculty123` | `FACULTY` | Read all + Update Marks (`PUT /api/marks/{id}`) |
| `ram` | `student123` | `STUDENT` | Read-only (`403 Forbidden` on mutations) |

## End-to-End Architecture
```mermaid
flowchart LR
    UI["React 18 Frontend (JWT Auth)"] --> GW["API Gateway (:8090)"]
    GW --> AUTH["Student Service + Spring Security JWT (:8095)"]
    GW --> CS["Course Service (:8082)"]
    GW --> MS["Marks Service (:8083)"]
    AUTH --> KAFKA["Kafka Topic: student-events"]
    KAFKA --> MS
    AUTH --> R4J["Resilience4J Circuit Breaker"]
    AUTH --> DB[("H2 / MySQL capstone_student_db")]
    GW --> EU["Eureka Server (:8761)"]
```
