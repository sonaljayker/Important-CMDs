# File Searching and Environment Variables

Windows Command Prompt commands for inspecting system variables, paths, and locating strings inside application logs or source files.

### 1. Locate Executables and Paths

| Command | Purpose |
| :--- | :--- |
| `where mvn` | Find Maven executable path |
| `where java` | Find Java executable path |
| `where git` | Find Git executable path |

---

### 2. Environment Variables

| Command | Purpose |
| :--- | :--- |
| `set` | Display all current session environment variables |
| `set NAME=value` | Set a temporary environment variable for current CMD session |
| `echo %PATH%` | Display active `PATH` variable |
| `echo %JAVA_HOME%` | Display configured `JAVA_HOME` path |

---

### 3. File and Text Searching with `findstr`

| Command | Purpose |
| :--- | :--- |
| `findstr "ERROR" app.log` | Search for line matching "ERROR" |
| `findstr /S /I "TODO" *.java` | Recursively (`/S`) search case-insensitively (`/I`) for "TODO" in Java files |
| `findstr /I "ERROR Exception Caused" application.log` | Search Spring Boot logs for critical error markers |
