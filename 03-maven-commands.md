# Maven Commands

Essential Apache Maven commands for building, packaging, and dependency management in Spring Boot applications.

| Command | Purpose |
| :--- | :--- |
| `mvn -version` | Check Maven version |
| `mvn clean` | Delete previous build (`target` folder) |
| `mvn compile` | Compile application source code |
| `mvn test` | Execute unit and integration tests |
| `mvn package` | Package compiled code into distribution format (JAR/WAR) |
| `mvn install` | Install artifact into local repository (`~/.m2/repository`) |
| `mvn clean install` | Clean and install project |
| `mvn clean package -DskipTests` | Build JAR without executing tests |
| `mvn spring-boot:run` | Start Spring Boot application |
| `mvn dependency:tree` | Display dependency tree hierarchy |
| `mvn dependency:resolve` | Resolve project dependencies |
| `mvn help:effective-pom` | Show effective POM after inheritance/interpolations |
| `mvn -U clean install` | Force check for updated releases/snapshots on remote repos |

---

### Maven Wrapper (mvnw)
When working on systems where Maven is not installed globally, use the Maven Wrapper:

```cmd
mvnw.cmd clean install
mvnw.cmd spring-boot:run
mvnw.cmd test
```
