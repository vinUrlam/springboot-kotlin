# springboot-kotlin

A bare-bones Spring Boot 3.x application written in Kotlin.

## Run locally

```bash
mvn spring-boot:run
```

## Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /health` | Custom health check |
| `GET /actuator/health` | Spring Actuator health |

## Docker

```bash
docker build -t springboot-kotlin:latest .
docker run -p 8080:8080 springboot-kotlin:latest
```
