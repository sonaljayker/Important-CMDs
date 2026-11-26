# Important CMDs: Java & Spring Boot Developer Reference

A comprehensive, categorized Windows Command Prompt cheat sheet designed for developers building backend microservices with **Java 25**, **Spring Boot**, **Maven**, **PostgreSQL**, **Docker**, **RabbitMQ**, **Redis**, and **Kubernetes**.

---

## 📑 Command Categories & Documentation

| # | Topic | File Link | Description |
| :-: | :--- | :--- | :--- |
| **01** | **Windows Basics** | [01-basic-cmd-commands.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/01-basic-cmd-commands.md) | File navigation, directory management, and system navigation. |
| **02** | **Java & JDK** | [02-java-jdk-commands.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/02-java-jdk-commands.md) | Java runtime, compiler check, `JAVA_HOME`, `jps`, `jcmd`, thread dumps. |
| **03** | **Apache Maven** | [03-maven-commands.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/03-maven-commands.md) | Build lifecycles, packaging, dependency resolution, and wrapper (`mvnw.cmd`). |
| **04** | **Spring Boot** | [04-spring-boot-commands.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/04-spring-boot-commands.md) | Running profiles, custom ports, JVM heap options, and execution tips. |
| **05** | **Git Version Control** | [05-git-commands.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/05-git-commands.md) | Branching, staging, stashing, log exploration, and remote sync. |
| **06** | **Docker & Compose** | [06-docker-commands.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/06-docker-commands.md) | Container lifecycle, Docker Compose background stacks, volume cleanup. |
| **07** | **Network & Ports** | [07-network-and-port-commands.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/07-network-and-port-commands.md) | `netstat`, IP inspection, and 3-step process to kill locked ports. |
| **08** | **Process Management** | [08-windows-process-management.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/08-windows-process-management.md) | Tasklist inspection, force-killing PIDs, image filtering. |
| **09** | **PostgreSQL** | [09-postgresql-commands.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/09-postgresql-commands.md) | Local and Docker psql access, database schemas, tables, and roles. |
| **10** | **Redis** | [10-redis-commands.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/10-redis-commands.md) | `redis-cli` in Docker, key management, database clearing, and statistics. |
| **11** | **Search & Env Vars** | [11-file-searching-and-env-vars.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/11-file-searching-and-env-vars.md) | Finding binary paths (`where`), session variables, log scanning with `findstr`. |
| **12** | **cURL API Testing** | [12-curl-api-testing.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/12-curl-api-testing.md) | Terminal HTTP requests: GET, POST JSON, PUT, DELETE, and JWT headers. |
| **13** | **Kubernetes (kubectl)** | [13-kubernetes-commands.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/13-kubernetes-commands.md) | Pods, services, cluster info, manifests, container log streaming. |
| **14** | **CMD Shortcuts** | [14-cmd-shortcuts.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/14-cmd-shortcuts.md) | Terminal history (`F7`/`F8`), auto-completion (`Tab`), termination (`Ctrl+C`). |
| **15** | **Essentials Checklist** | [15-developer-essentials-checklist.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/15-developer-essentials-checklist.md) | Top 20 foundational commands checklist for daily backend work. |
| **16** | **Spring Boot Workflow**| [16-real-world-spring-boot-workflow.md](file:///C:/Users/sonal/R%26D/Important%20CMDs/16-real-world-spring-boot-workflow.md) | Practical end-to-end local microservice build and 3-terminal architecture. |

---

### Quick Starters

#### 1. Free Port 8080 (or any blocked port)
```cmd
netstat -ano | findstr :8080
tasklist /FI "PID eq <PID>"
taskkill /PID <PID> /F
```

#### 2. Run Spring Boot Service
```cmd
mvn clean package -DskipTests
java -jar target\application.jar --spring.profiles.active=dev
```

#### 3. Test Actuator Health
```cmd
curl http://localhost:8080/actuator/health
```
