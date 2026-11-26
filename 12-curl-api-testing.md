# API Testing using cURL

Perform rapid HTTP requests directly from CMD to test Spring Boot endpoints without launching Postman.

### 1. HTTP GET
```cmd
curl http://localhost:8080/api/v1/users
```

### 2. HTTP POST (JSON Payload)
```cmd
curl -X POST http://localhost:8080/api/v1/users -H "Content-Type: application/json" -d "{\"name\":\"Sonal\",\"email\":\"test@example.com\"}"
```

### 3. HTTP PUT (Update Record)
```cmd
curl -X PUT http://localhost:8080/api/v1/users/1 -H "Content-Type: application/json" -d "{\"name\":\"Updated\"}"
```

### 4. HTTP DELETE
```cmd
curl -X DELETE http://localhost:8080/api/v1/users/1
```

### 5. Authorized Request with JWT Bearer Token
```cmd
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" http://localhost:8080/api/v1/users
```

### 6. Spring Boot Actuator Health Check
```cmd
curl http://localhost:8080/actuator/health
```

> [!TIP]
> In Windows CMD, inner double-quotes in JSON strings must be escaped with a backslash `\"` (e.g., `\"name\":\"value\"`).
