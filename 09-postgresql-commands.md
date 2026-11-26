# PostgreSQL Commands

Commands for connecting to and interacting with PostgreSQL either installed locally or running in a Docker container.

### 1. Local PostgreSQL

- **Check Version:**
  ```cmd
  psql --version
  ```

- **Connect to PostgreSQL:**
  ```cmd
  psql -U postgres -h localhost -p 5432
  ```

---

### 2. Docker PostgreSQL

- **Connect via Docker Exec:**
  ```cmd
  docker exec -it postgres-container psql -U postgres
  ```

---

### 3. Essential `psql` Meta-Commands

| Command | Purpose |
| :--- | :--- |
| `\l` | List all databases |
| `\c database_name` | Connect to specific database |
| `\dt` | List tables in current database |
| `\du` | List database users and roles |
| `\d table_name` | Describe schema/columns of a table |
| `\conninfo` | Show current connection details |
| `\q` | Exit PostgreSQL interactive terminal |
