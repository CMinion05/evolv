# Evolv

Workouts, nutrition, progress, social and AI coaching on one platform.
Modular monolith: Spring Boot 3 + PostgreSQL + Redis (Kafka and AI in later phases). React frontend to follow.

## Run locally
```bash
docker compose up -d postgres redis      # infra only
cd backend && mvn spring-boot:run         # app on :8080
curl localhost:8080/actuator/health
```
Swagger UI: http://localhost:8080/swagger-ui.html

## Tests
```bash
cd backend && mvn verify                  # needs Docker for Testcontainers
```

## Layout
`backend/` Spring Boot modules (identity, workout, nutrition, progress) · `frontend/` React+TS · `infra/` · `docs/` (ADRs; PRD lives in the shared doc)

## Next
Sprint 1, task 3: JWT auth (register / login / refresh).
