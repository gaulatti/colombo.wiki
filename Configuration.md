# Configuration

All configuration is driven by environment variables. A `.env` file in the project root (or one directory above it) is loaded automatically via `spring.config.import`.

## Environment Variables

### Database

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/colombo` | JDBC connection URL. Also accepted as `DB_URL`. |
| `DATABASE_USER` | `colombo` | Database username. Also accepted as `DB_USERNAME`. |
| `DATABASE_PASSWORD` | `colombo` | Database password. Also accepted as `DB_PASSWORD`. |

### HTTP Server

| Variable | Default | Description |
|---|---|---|
| `PORT` | `8080` | HTTP management/actuator port. |

### FTP Server

| Variable | Default | Description |
|---|---|---|
| `colombo.ftp.port` | `2121` | Port the FTP control connection listens on. Set to `21` in production. |

### Security

| Variable | Default | Description |
|---|---|---|
| `COLOMBO_MASTER_PASSWORD` | _(unset)_ | Owner-only bypass password. When set and matched, skips CMS validation and creates a synthetic support session. Also accepted as `COLOMBO_DEV_PASSWORD` (legacy). See [CMS Integration → Master Password](CMS-Integration#master-password-support-mode). |

### Schema Management (Flyway)

| Variable | Default | Description |
|---|---|---|
| `FLYWAY_ENABLED` | `true` | Enable or disable Flyway migrations on startup. |
| `FLYWAY_BASELINE_ON_MIGRATE` | `false` | Set to `true` when applying Flyway to an existing database for the first time. |
| `JPA_DDL_AUTO` | `validate` | Hibernate DDL mode. `validate` is recommended in production; `create-drop` only for tests. |

## `.env` File

Create a `.env` file at the project root (never committed — it is `.gitignore`d):

```dotenv
DATABASE_URL=jdbc:postgresql://localhost:5432/colombo
DATABASE_USER=colombo
DATABASE_PASSWORD=supersecret

PORT=8080
COLOMBO_MASTER_PASSWORD=change-me-in-production

FLYWAY_ENABLED=true
FLYWAY_BASELINE_ON_MIGRATE=false
JPA_DDL_AUTO=validate
```

An `.env.example` template should be kept in version control.

## `application.properties` Reference

```properties
# .env loading (resolved at startup)
spring.config.import=optional:file:.env[.properties],optional:file:../.env[.properties]

spring.application.name=colombo
server.port=${PORT:8080}

colombo.ftp.port=2121

# Database
spring.datasource.url=${DATABASE_URL:${DB_URL:jdbc:postgresql://localhost:5432/colombo}}
spring.datasource.username=${DATABASE_USER:${DB_USERNAME:colombo}}
spring.datasource.password=${DATABASE_PASSWORD:${DB_PASSWORD:colombo}}
spring.datasource.driver-class-name=org.postgresql.Driver

# JPA
spring.jpa.hibernate.ddl-auto=${JPA_DDL_AUTO:validate}
spring.jpa.open-in-view=false

# Flyway
spring.flyway.enabled=${FLYWAY_ENABLED:true}
spring.flyway.locations=classpath:db/migration
spring.flyway.baseline-on-migrate=${FLYWAY_BASELINE_ON_MIGRATE:false}
spring.flyway.baseline-version=0
```

## Passive Port Range

The FTP passive port range is hard-coded to **60000–60100** in `FtpServerConfig`. Ensure these ports are open on your firewall / security group for data transfers to work.
