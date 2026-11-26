# Redis Commands

Commands for connecting to and interacting with Redis, commonly used for distributed caching, sessions, and messaging.

### 1. Connect via Docker

Connect to an interactive Redis CLI inside a running Docker container:

```cmd
docker exec -it redis-container redis-cli
```

---

### 2. Essential Redis CLI Commands

| Command | Purpose |
| :--- | :--- |
| `PING` | Health check (returns `PONG`) |
| `INFO` | Display comprehensive server info and stats |
| `DBSIZE` | Return total number of keys in current database |
| `KEYS *` | List all keys (avoid running on large production datasets) |
| `GET mykey` | Fetch value stored at `mykey` |
| `SET mykey hello` | Set string value at `mykey` |
| `DEL mykey` | Delete `mykey` |
| `FLUSHDB` | Delete all keys in current database |

> [!CAUTION]
> `FLUSHDB` deletes all keys in the currently selected database. `FLUSHALL` purges all databases entirely.
