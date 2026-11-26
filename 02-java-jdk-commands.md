# Java / JDK Commands

Diagnostic, environment, and runtime commands for Java developers (Java 8 - Java 25+).

| Command | Purpose |
| :--- | :--- |
| `java -version` | Check installed Java version |
| `javac -version` | Check Java compiler version |
| `where java` | Find Java executable path |
| `where javac` | Find Java compiler path |
| `echo %JAVA_HOME%` | Check `JAVA_HOME` value |
| `set JAVA_HOME` | Display `JAVA_HOME` configuration |
| `set PATH` | Display current `PATH` environment variable |
| `jps -l` | List running Java processes with full package names |
| `jstack PID` | Generate thread dump for a running JVM process |
| `jcmd PID VM.version` | Check detailed JVM version |
| `jcmd PID Thread.print` | Print thread dump using `jcmd` |
| `jstat -gc PID` | Monitor garbage collection statistics |

> [!NOTE]
> Diagnostic tools such as `jps`, `jstack`, `jcmd`, and `jstat` are included in the JDK installation `bin` directory. Ensure `%JAVA_HOME%\bin` is added to your system `PATH`.
