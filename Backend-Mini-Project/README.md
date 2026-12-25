# Backend Mini-Project: Student Management Microservices

**Student:** Raghavendra  

## Components Mapped Across Completed Labs
| Component | Source Lab Folder | Port |
|---|---|---|
| Eureka Discovery Server | `../Day-09-Eureka-Spring-Cloud/eureka-server/` | `8761` |
| API Gateway (Spring Cloud Gateway) | `../Day-10-Spring-Cloud-Gateway/` | `8080` |
| Student Registration Service (OpenFeign + LoadBalancer) | `../Day-09-Eureka-Spring-Cloud/student-service/` | `8081` |
| Course Management Service | `../Day-09-Eureka-Spring-Cloud/course-service/` | `8082` |
| Marks Management Service | `../Day-09-Eureka-Spring-Cloud/marks-service/` | `8083` |
| Circuit Breaker (Resilience4J) | `../Day-11-Circuit-Breaker-Resilience4J/` | `8085` |
| Kafka Event Producer & Consumer (`student-events`) | `../Day-12-Apache-Kafka/` | `8086` / `9092` |
| OpenAPI / Swagger UI Docs | `../Day-06-OpenAPI-Swagger/` | `8080` |
| Spring Data JPA + MySQL scripts | `../Day-02-Spring-Data-JPA/database/` & `../Day-03-JPA-Advanced/database/` | `3306` / H2 |
| JUnit 5 + Mockito + MockMvc Suite | `../Day-05-Spring-Testing/` | — |

## Architecture Diagram
```mermaid
flowchart LR
    Client["Client / Postman / React UI"] --> GW["API Gateway (:8080)"]
    GW --> SS["Student Service (:8081)"]
    GW --> CS["Course Service (:8082)"]
    GW --> MS["Marks Service (:8083)"]
    SS -. OpenFeign + Resilience4J .-> CS
    SS -. OpenFeign .-> MS
    SS --> KAFKA["Kafka Topic: student-events"]
    KAFKA --> MS
    SS --> EU["Eureka Server (:8761)"]
    CS --> EU
    MS --> EU
    GW --> EU
```
