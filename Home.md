# Colombo Wiki

Welcome to the official Colombo documentation.

Colombo is a **multi-tenant FTP server** built on Spring Boot and Apache FTP Server. It authenticates users via external CMS-issued credentials, and after a successful upload it pushes files to Amazon S3 and notifies the CMS via a photo-callback webhook. There is no static credential storage — every session is credential-less until the CMS grants it.

## Table of Contents

| Page | What you'll find |
|---|---|
| [Architecture](Architecture) | System overview, component diagram, request flows |
| [Configuration](Configuration) | All environment variables and application properties |
| [Development](Development) | Local setup, dev workflow, Makefile targets, build |
| [Deployment](Deployment) | Docker, GitHub Actions CI/CD, secrets and variables |
| [Tenant Management](Tenant-Management) | Database schema, CLI tool, API key rotation |
| [CMS Integration](CMS-Integration) | Validation endpoint, photo-callback contract, master password |

## Quick Start

```bash
# 1. Clone and enter the project
git clone <repo-url>
cd colombo

# 2. Copy and fill in environment variables
cp .env.example .env   # edit DATABASE_URL, COLOMBO_MASTER_PASSWORD, etc.

# 3. Start the dev session (requires tmux)
make dev

# 4. Or run directly in the current terminal
make run
```

The FTP server starts on port **2121** in development (`colombo.ftp.port=2121`) and the HTTP management server on port **8080** by default.

## Project Layout

```
colombo/
├── src/main/java/com/gaulatti/colombo/
│   ├── ColomboApplication.java          # Spring Boot entry point
│   ├── config/
│   │   ├── AppConfig.java               # RestTemplate bean
│   │   └── FtpServerConfig.java         # FTP server bootstrap & lifecycle
│   ├── ftp/
│   │   ├── ColomboFtplet.java           # FTP lifecycle interceptor (upload → S3 → callback)
│   │   ├── ColomboUserManager.java      # FTP UserManager (CMS-backed auth)
│   │   ├── SessionData.java             # Per-session state (tenant + credentials)
│   │   └── SessionUploadCredentials.java # AWS STS credential holder
│   ├── model/
│   │   └── Tenant.java                  # JPA entity
│   └── repository/
│       └── TenantRepository.java        # Spring Data repository
├── src/main/resources/
│   ├── application.properties
│   └── db/migration/V1__init.sql        # Flyway baseline schema
├── scripts/
│   └── tenants-cli.sh                   # Interactive tenant CRUD tool
├── Makefile                             # Common dev/build targets
├── dev.sh                               # tmux dev-session launcher
└── Dockerfile                           # Multi-stage production image
```
