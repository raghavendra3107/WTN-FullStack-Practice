# Capstone Project — End-to-End Student Management Full-Stack App

**Student:** Raghavendra  
**Frontend:** React 18 + Vite (`frontend/`)  
**Backend:** Spring Boot 3.3.1 + Spring Security + HS256 JWT + RBAC (`student-service/`) + Microservices (`course-service/`, `marks-service/`, `api-gateway/`, `eureka-server/`)  
**Database:** H2 in-memory (standalone) + MySQL 8 schema (`database/capstone_mysql_schema.sql`)  
**Documentation:** `documentation/README.md`  

## Output Screenshots
- `screenshots/capstone-jwt-rbac-output.png` — Live `401 Unauthorized`, HS256 JWT Login, `403 Forbidden` (Student deleting), `200`/`201` (Admin & Faculty RBAC)!
- `screenshots/capstone-login-ui.png` — Live Capstone React Login Page.
- `screenshots/capstone-dashboard-ui.png` — Live Capstone React Authenticated Dashboard (`ADMIN`: Raghavendra).
