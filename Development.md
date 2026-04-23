# Development

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| JDK | 21+ | Eclipse Temurin recommended |
| Maven | bundled (`./mvnw`) | No separate install needed |
| PostgreSQL | 14+ | Local or Docker |
| tmux | any | Required for `make dev` / `dev.sh` |
| Docker | any | Optional, for container workflow |

## First-Time Setup

```bash
# 1. Clone
git clone <repo-url>
cd colombo

# 2. Create your local .env
cp .env.example .env
# Edit DATABASE_URL, DATABASE_USER, DATABASE_PASSWORD, etc.

# 3. Create the database (if running PostgreSQL locally)
createdb colombo

# 4. Build (downloads dependencies, compiles, runs Flyway on first run)
make build
```

Flyway applies `V1__init.sql` on the first startup, creating the `tenants` table.

## Running the Application

### tmux dev session (recommended)

```bash
make dev
```

Opens a tmux session named `colombo-dev`:

- **Left pane** — Spring Boot app (`./mvnw spring-boot:run`)
- **Right pane** — interactive helper shell (git, curl, logs, etc.)

Mouse support and a 100 000-line scroll-back buffer are enabled automatically. When the backend process exits, the tmux session is killed automatically.

To re-attach to an existing session:

```bash
make dev-attach
```

To stop the session:

```bash
make dev-stop
```

### Direct run (no tmux)

```bash
make run
# or
./mvnw spring-boot:run
```

## Makefile Targets

| Target | Description |
|---|---|
| `make help` | Print all available targets |
| `make dev` | Start tmux dev session (delegates to `./dev.sh`) |
| `make dev-attach` | Attach to existing `colombo-dev` tmux session |
| `make dev-stop` | Kill the `colombo-dev` tmux session |
| `make tenants` | Launch the interactive tenant CRUD CLI |
| `make run` | Run the application in the current terminal |
| `make build` | Compile (skip tests) |
| `make test` | Run the test suite |
| `make package` | Build the runnable JAR (skip tests) |
| `make clean` | Remove build outputs |
| `make docker-build` | Build Docker image tagged `colombo:local` |
| `make docker-run` | Run `colombo:local` with `.env` file on port 8080 |

## Build

```bash
# Compile only
make build

# Package (produces target/*.jar)
make package

# Run tests
make test

# Clean
make clean
```

## FTP Port in Development

`application.properties` sets `colombo.ftp.port=2121` so you can run without root privileges. Override in `.env` for any other port.

You can test uploads from the command line:

```bash
# Using curl
curl -T myfile.jpg ftp://localhost:2121/myfile.jpg --user "ftpuser:password"

# Using ftp CLI
ftp -n localhost 2121
quote USER ftpuser
quote PASS password
put myfile.jpg
```

## Reference Links

- [Official Apache Maven documentation](https://maven.apache.org/guides/index.html)
- [Spring Boot Maven Plugin](https://docs.spring.io/spring-boot/4.0.5/maven-plugin)
- [Spring Boot Reference — Web](https://docs.spring.io/spring-boot/4.0.5/reference/web/servlet.html)
- [Spring Boot Reference — Actuator / Prometheus](https://docs.spring.io/spring-boot/4.0.5/reference/actuator/metrics.html#actuator.metrics.export.prometheus)
- [Spring Security Guide](https://spring.io/guides/gs/securing-web/)
- [Building REST services with Spring](https://spring.io/guides/tutorials/rest/)
