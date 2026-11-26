# Network and Port Commands

Essential Windows networking commands for troubleshooting connectivity, DNS, and `Port already in use` conflicts.

| Command | Purpose |
| :--- | :--- |
| `ipconfig` | Display basic IP configuration |
| `ipconfig /all` | Display detailed network configuration |
| `ipconfig /flushdns` | Clear DNS resolver cache |
| `ping google.com` | Test network reachability |
| `nslookup google.com` | Query DNS server for domain records |
| `tracert google.com` | Trace packet route to destination |
| `hostname` | Print computer/host name |
| `netstat -ano` | Display active TCP/UDP connections and process IDs (PID) |
| `netstat -ano \| findstr :8080` | Check if port 8080 is listening or active |
| `curl http://localhost:8080` | Send HTTP GET request |
| `curl -I https://google.com` | Fetch only HTTP response headers |

---

### How to Free a Blocked Port (e.g., 8080)

When Spring Boot throws `java.net.BindException: Address already in use: bind`:

#### Step 1: Find Process ID (PID)
```cmd
netstat -ano | findstr :8080
```
*Example Output:*
```
TCP    0.0.0.0:8080    0.0.0.0:0    LISTENING    12345
```

#### Step 2: Identify Process Name
```cmd
tasklist /FI "PID eq 12345"
```

#### Step 3: Force Kill Process
```cmd
taskkill /PID 12345 /F
```

> [!TIP]
> Memorizing these 3 steps will save hours of debugging locked server ports!
