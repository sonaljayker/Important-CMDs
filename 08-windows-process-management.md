# Windows Process Management

Commands to inspect, manage, and terminate running processes in Windows Command Prompt.

| Command | Purpose |
| :--- | :--- |
| `tasklist` | List all running tasks/processes |
| `tasklist /FI "IMAGENAME eq java.exe"` | Filter and find only Java processes |
| `taskkill /PID 1234 /F` | Force kill process with PID 1234 |
| `taskkill /IM java.exe /F` | Force kill all running Java processes |
| `start notepad` | Open Notepad in a separate window |
| `start .` | Open current directory in Windows File Explorer |
| `shutdown /s /t 0` | Shut down Windows immediately |
| `shutdown /r /t 0` | Restart Windows immediately |

> [!WARNING]
> Use `taskkill /IM java.exe /F` with caution: it forcibly kills **every** Java process on your machine, which may include your IDE, background build daemons (Gradle/Maven daemons), or other running services.
