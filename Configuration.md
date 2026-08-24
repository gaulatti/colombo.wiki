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
| `PORT` | `8080` | HTTP server port for actuator endpoints and `POST /upload`. |

### FTP Server

| Variable | Default | Description |
|---|---|---|
| `COLOMBO_FTP_PORT` | `2121` | Port the FTP control connection listens on. Set to `21` in production. |
| `COLOMBO_FTP_PASSIVE_PORTS` | `60000-60100` | Passive data port range (Apache FTP range expression, e.g. `60000-60009`). One port per expected concurrent upload is sufficient — narrow this when doing port-forwarding on a home router or NAT device. |
| `COLOMBO_FTP_PASSIVE_EXTERNAL_ADDRESS` | _(unset)_ | Optional public IPv4 address to advertise in FTP PASV replies when Colombo is behind NAT or a load balancer. Leave unset for local development. |

### Security

| Variable | Default | Description |
|---|---|---|
| `COLOMBO_MASTER_PASSWORD` | _(unset)_ | Owner-only bypass password. When set and matched, skips CMS validation and creates a synthetic support session. Also accepted as `COLOMBO_DEV_PASSWORD` (legacy). See [CMS Integration → Master Password](CMS-Integration#master-password-support-mode). |
| `COLOMBO_METRICS_TOKEN` | _(required)_ | Dedicated bearer token for `GET /actuator/prometheus`; must contain at least 16 characters. Do not reuse a user or CMS credential. |
| `COLOMBO_BUILD_VERSION` | `development` | Immutable build identifier exported by `colombo_service_info`; production images use the Git commit SHA. |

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
COLOMBO_FTP_PORT=2121
COLOMBO_FTP_PASSIVE_PORTS=60000-60100
# COLOMBO_FTP_PASSIVE_EXTERNAL_ADDRESS=203.0.113.10
COLOMBO_MASTER_PASSWORD=change-me-in-production
COLOMBO_METRICS_TOKEN=replace-with-at-least-16-random-characters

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

colombo.ftp.port=${COLOMBO_FTP_PORT:2121}
colombo.ftp.passive-ports=${COLOMBO_FTP_PASSIVE_PORTS:60000-60100}
colombo.ftp.passive-external-address=${COLOMBO_FTP_PASSIVE_EXTERNAL_ADDRESS:}
colombo.metrics.token=${COLOMBO_METRICS_TOKEN:}
colombo.build.version=${COLOMBO_BUILD_VERSION:development}

management.endpoints.web.exposure.include=health,prometheus
management.endpoint.health.show-details=never
management.metrics.tags.application=colombo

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

The passive port range is set via `COLOMBO_FTP_PASSIVE_PORTS` (default `60000-60100`). You only need **one port per concurrent upload**. If you are behind a home router or NAT, set this to the smallest range you need:

```dotenv
# Example: supports up to 5 concurrent uploads
COLOMBO_FTP_PASSIVE_PORTS=60000-60004
```

Ensure the configured ports are open inbound on your firewall, security group, and forwarded on your router.

If the FTP server is behind NAT and clients cannot connect to the passive data socket, set `COLOMBO_FTP_PASSIVE_EXTERNAL_ADDRESS` to the public address clients should use.
