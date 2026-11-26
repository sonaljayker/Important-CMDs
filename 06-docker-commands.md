# Docker & Docker Compose Commands

Essential container management commands for Spring Boot microservices, databases, and message brokers.

### Docker CLI Commands

| Command | Purpose |
| :--- | :--- |
| `docker --version` | Check Docker version |
| `docker info` | Display system-wide Docker information |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (running and stopped) |
| `docker images` | List locally stored images |
| `docker pull postgres:16-alpine` | Download image from registry |
| `docker build -t myapp .` | Build an image from a Dockerfile |
| `docker run IMAGE` | Run a container from an image |
| `docker stop CONTAINER` | Gracefully stop container |
| `docker start CONTAINER` | Start a stopped container |
| `docker restart CONTAINER` | Restart a container |
| `docker rm CONTAINER` | Remove container |
| `docker rmi IMAGE` | Remove Docker image |
| `docker logs CONTAINER` | View container logs |
| `docker logs -f CONTAINER` | Follow live container logs |
| `docker exec -it CONTAINER sh` | Open interactive shell inside container |
| `docker stats` | Monitor live container resource usage |
| `docker system df` | Display Docker disk usage |
| `docker system prune` | Clean up unused containers, networks, and dangling images |

---

### Docker Compose Commands

| Command | Purpose |
| :--- | :--- |
| `docker compose up -d` | Start all defined services in the background |
| `docker compose down` | Stop and remove service containers and networks |
| `docker compose down -v` | Stop containers and delete associated persistent volumes (Caution: database data may be lost) |
| `docker compose ps` | Show status of running services in current compose file |
| `docker compose logs -f` | Follow combined logs across all services |
| `docker compose restart` | Restart all services |
| `docker compose up -d --build` | Rebuild images and restart services in background |
