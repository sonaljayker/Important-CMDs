# Real-World Spring Boot Developer Workflow

A step-by-step development sequence when running and verifying a Spring Boot microservice locally.

### Standard Workflow Script

```cmd
:: 1. Navigate to project
cd /d D:\Projects\ark-fintech-service

:: 2. Check Java and Maven
java -version
mvn -version

:: 3. Check Git status
git status

:: 4. Build application (skip tests for quick dev feedback)
mvn clean package -DskipTests

:: 5. Start application
java -jar target\ark-fintech-service.jar

:: 6. Check running port in another CMD window
netstat -ano | findstr :8080

:: 7. Test API health
curl http://localhost:8080/actuator/health

:: 8. Stop application
Ctrl + C
```

---

### Recommended 3-Terminal Setup
When developing microservices locally, keep 3 dedicated terminal sessions:

1. **Terminal 1 (Application):** Spring Boot application run (`java -jar` or `mvn spring-boot:run`) and console logs.
2. **Terminal 2 (Infrastructure):** Docker containers and logs (`docker compose up`, PostgreSQL, Redis, RabbitMQ).
3. **Terminal 3 (Developer Operations):** Git commands, Maven builds, and cURL API testing.
