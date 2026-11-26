# Spring Boot Commands

Commands for running and configuring Spring Boot microservices locally.

### 1. Run using Maven Plugin

- **Standard Run:**
  ```cmd
  mvn spring-boot:run
  ```

- **Run with Specific Profile:**
  ```cmd
  mvn spring-boot:run -Dspring-boot.run.profiles=dev
  ```

- **Run on a Custom Port:**
  ```cmd
  mvn spring-boot:run -Dspring-boot.run.arguments="--server.port=8081"
  ```

---

### 2. Run Packaged JAR File

- **Standard Execution:**
  ```cmd
  java -jar target\application.jar
  ```

- **Run with Specific Profile:**
  ```cmd
  java -jar target\application.jar --spring.profiles.active=dev
  ```

- **Run with Custom Memory (JVM Flags):**
  ```cmd
  java -Xms512m -Xmx2g -jar target\application.jar
  ```

---

### 3. Stop Application
To gracefully terminate the running Spring Boot application in CMD:
```
Ctrl + C
```
