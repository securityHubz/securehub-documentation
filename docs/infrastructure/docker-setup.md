# Docker Setup

[SecureHub Docs](../../README.md) › Infrastructure › Docker Setup

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Phase 1: the `postgres` service is written and tested in `securehub-infrastructure` (under review). The `api` service is planned for Phase 3. | 2026-11-29 |

---

## 1. Introduction

SecureHub uses **Docker** and **Docker Compose** to provide a reproducible local runtime for the components that are not SaaS: PostgreSQL and the SecureHub API. Auth0 is a cloud service and is **not** containerized. Every environment, including local, uses an Auth0 tenant.

The Compose configuration will live in the `securehub-infrastructure` repository. Everything below is a **proposed design** with illustrative files.

## 2. Purpose

- Define which components run in containers locally.
- Provide an illustrative, secure-by-default Compose design.
- Define container security guidelines for the API image.
- List common commands and verification tests.

## 3. Scope

| Component | Runs in Docker locally? | Status |
|-----------|-------------------------|--------|
| PostgreSQL | **Yes** | Planned |
| SecureHub API | Yes (or `dotnet run` on the host during active development) | Proposed |
| Four React SPAs | Open: host dev servers are simpler for hot reload | Open (decide during Phase 1) |
| Auth0 | **No.** SaaS. | n/a |
| Keycloak | Yes, in the future Keycloak phase | Future |

## 4. How It Works: Local Topology (Proposed)

```mermaid
flowchart LR
    subgraph HOST["Developer workstation"]
        BROWSER(["Browser"])
        SPAS["SPA dev servers<br/>localhost:3000-3003"]
        subgraph COMPOSE["Docker Compose project: securehub"]
            subgraph NET["backend network"]
                API["api container<br/>ASP.NET Core, port 8080"]
                PG[("postgres container<br/>port 5432")]
                KC["keycloak container<br/>future"]
            end
            VOL[("postgres-data volume")]
        end
    end
    AUTH0["Auth0 dev tenant<br/>cloud"]

    BROWSER --> SPAS
    BROWSER -->|"127.0.0.1:5080"| API
    BROWSER -->|"OIDC redirects"| AUTH0
    API -->|"JWKS over HTTPS"| AUTH0
    API --> PG
    PG --- VOL

    classDef future stroke-dasharray: 5 5
    class KC future
```

## 5. Illustrative Compose File (Proposed)

This is the target design once the API exists. **Phase 1 implements only the `postgres` service.** The `api` service is added in Phase 3, because Compose refuses to load the whole project while its `env_file` (`../securehub-api/.env`) is missing.

```yaml
# securehub-infrastructure/docker-compose.yml (illustrative, proposed)
# ${...} values come from this repository's .env (git-ignored). See .env.example.
# The api service also loads the API repository's own .env (env_file below).
name: securehub

services:
  postgres:
    image: postgres:${POSTGRES_IMAGE_TAG:?Set POSTGRES_IMAGE_TAG in .env}
    environment:
      POSTGRES_DB: ${POSTGRES_DB:?Set POSTGRES_DB in .env}
      POSTGRES_USER: ${POSTGRES_USER:?Set POSTGRES_USER in .env}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}
      # Read by the init scripts to give the API's least-privilege role its login password
      API_DB_USER: ${API_DB_USER:?Set API_DB_USER in .env}
      API_DB_PASSWORD: ${API_DB_PASSWORD:?Set API_DB_PASSWORD in .env}
    ports:
      - "127.0.0.1:${POSTGRES_HOST_PORT:?Set POSTGRES_HOST_PORT in .env}:5432"   # localhost only; host port configurable
    volumes:
      # PostgreSQL 18+ images keep data under /var/lib/postgresql (PGDATA=/var/lib/postgresql/18/docker).
      # A volume at the old /var/lib/postgresql/data path makes the 18+ image refuse to start.
      - postgres-data:/var/lib/postgresql
      - ./postgres/init:/docker-entrypoint-initdb.d:ro   # creates least-privilege roles (no secrets in scripts)
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    networks: [backend]

  api:
    build:
      context: ../securehub-api
    env_file:
      # The API's own settings: Auth0, CORS allow-list, Management API client. Compose fails if the file is missing.
      - ../securehub-api/.env
    environment:
      # Overrides the same key from env_file: inside Compose the database host is the postgres service.
      ConnectionStrings__SecureHubDb: "Host=postgres;Port=5432;Database=${POSTGRES_DB};Username=${API_DB_USER};Password=${API_DB_PASSWORD}"
    ports:
      - "127.0.0.1:5080:8080"          # host 5080 (5000 is taken by macOS AirPlay Receiver); container images listen on 8080
    depends_on:
      postgres:
        condition: service_healthy
    networks: [backend]

volumes:
  postgres-data:

networks:
  backend:
```

Design notes:

| Choice | Reason |
|--------|--------|
| `${VAR:?message}` | Compose refuses to start if a required variable is missing, so there are no silent defaults and no default passwords |
| Ports bound to `127.0.0.1` | Database and API are not reachable from other machines on the network |
| `$${POSTGRES_USER}` in the healthcheck | `$$` defers expansion to the container, which already has the variable |
| `pg_isready -h 127.0.0.1` in the healthcheck | During first-start initialization, the image runs a temporary server on the Unix socket only. Checking TCP keeps the service unhealthy until the init scripts have finished, so `depends_on: service_healthy` never starts the API against a half-initialized database. |
| Configurable host port (`POSTGRES_HOST_PORT`, default `5432` in `.env.example`) | A locally installed PostgreSQL often already listens on 5432. Developers change the host port in `.env` instead of editing the Compose file. Inside the Docker network the port is always 5432. |
| Separate `API_DB_USER` | The API connects with a least-privilege role, not the PostgreSQL superuser ([Database Architecture](database-architecture.md#6-database-roles-proposed)) |
| `API_DB_USER` and `API_DB_PASSWORD` passed to **both** services | The `postgres` init scripts need them to set the API role's password; the `api` service needs them in its connection string. Both read the same `.env` values, so they cannot drift apart. |
| Init scripts mounted read-only | Role and schema setup are reproducible. Scripts read passwords from the container environment, never contain them (example below). |
| `env_file: ../securehub-api/.env` for the API | The API's own settings (Auth0, the CORS allow-list, the Management API client) live in one file in the API repository. Without it, the containerized API would start with an empty CORS allow-list and every SPA call would be blocked. |
| `environment` overrides `env_file` | Compose gives `environment` precedence, so the connection string can point at the `postgres` service while the API's `.env` keeps a host-side value |
| Host port `5080` for the API | Port 5000 is used by the AirPlay Receiver on macOS 12 and later, so binding it fails or reaches the wrong service |
| No TLS between API and PostgreSQL locally | Acceptable on an isolated local Docker network only. Every other environment requires TLS (`SSL Mode=Require` or stricter in the connection string). |

> Compose checks `${VAR:?}` values only in the Compose file itself, not inside an `env_file`. The API should therefore refuse to start when a required setting such as `Auth0__Domain` is empty (proposed).

**Illustrative init script: setting the API role's password**

```bash
#!/usr/bin/env bash
# securehub-infrastructure/postgres/init/02-set-passwords.sh (illustrative, proposed)
# Runs once, on first start with an empty data volume, after 01-roles.sql has created the roles
# (see Database Architecture, section 6). The password comes from the container environment.
set -euo pipefail

psql -v ON_ERROR_STOP=1 --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" \
     -v api_user="$API_DB_USER" -v api_password="$API_DB_PASSWORD" <<'EOSQL'
ALTER ROLE :"api_user" WITH LOGIN PASSWORD :'api_password';
EOSQL
```

- The quoted `'EOSQL'` stops the shell from expanding anything inside the SQL. `psql` substitutes the variables itself, quoting `:"api_user"` as an identifier and `:'api_password'` as a literal, so special characters in the password cannot break the statement.
- `API_DB_USER` must match the role name created by the SQL script (`securehub_api`).
- Init scripts run **only when the data volume is empty**. To apply a changed password, run `ALTER ROLE` manually or recreate the volume with `docker compose down -v` (which deletes all local data).
- Passwords for `securehub_migrator` and `securehub_readonly` follow the same pattern once their tooling is decided ([OD-14](../architecture/high-level-architecture.md#open-decisions)).

## 6. API Container Image Guidelines (Proposed)

```dockerfile
# securehub-api/Dockerfile (illustrative; .NET 10 LTS per AD-11; project path is a placeholder)
ARG DOTNET_VERSION=10.0

FROM mcr.microsoft.com/dotnet/sdk:${DOTNET_VERSION} AS build
WORKDIR /src
COPY . .
RUN dotnet publish <API_PROJECT_PATH> -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:${DOTNET_VERSION} AS runtime
WORKDIR /app
COPY --from=build /app/publish .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "<API_ASSEMBLY>.dll"]
```

| Guideline | Why |
|-----------|-----|
| Multi-stage build | SDK and source code do not ship in the runtime image |
| Run as non-root (`USER $APP_UID`, provided by Microsoft .NET images) | Limits impact of a container compromise |
| `.dockerignore` excluding `.env`, `bin/`, `obj/`, `.git/` | Prevents secrets and junk from entering the build context |
| No secrets in `ARG`, `ENV`, or copied files | Image layers are inspectable by anyone with the image |
| Pin base image versions (and later digests) | Reproducible builds; controlled updates. The `10.0` tags follow .NET 10 patch releases, matching the update policy in [AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline). |
| Scan images for vulnerabilities | Detect vulnerable OS and runtime packages ([OD-18](../architecture/high-level-architecture.md#open-decisions)) |

## 7. Common Commands

```bash
# From securehub-infrastructure/
cp .env.example .env          # then fill in values locally
docker compose up -d          # start in background
docker compose ps             # status and health
docker compose logs -f api    # follow API logs
docker compose down           # stop and remove containers (data volume kept)
docker compose down -v        # also DELETE the database volume: destroys all local data
```

## 8. Security Considerations

- **`.env` is never committed.** `.env.example` documents variables without values.
- **No default or weak passwords**, even locally. Development habits carry into production.
- **Do not mount the Docker socket** into containers.
- **Do not run containers as root** unless an official image requires it for initialization.
- **Volumes contain real data**, though fictitious in development. Do not commit volume directories or database dumps.
- **Keep images updated**, rebuilding regularly to pick up security patches.

## 9. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| DOCK-01 | `docker compose up` with `.env` missing a required variable | Compose fails with the configured message |
| DOCK-02 | `docker compose ps` after start | `postgres` healthy; `api` running |
| DOCK-03 | Connect to port 5432 from another machine on the LAN | Connection refused |
| DOCK-04 | `docker compose exec api id` | Non-root user |
| DOCK-05 | Inspect image history (`docker history`) | No secrets in any layer |
| DOCK-06 | API calls Auth0 JWKS from inside the container | Succeeds (outbound HTTPS available) |
| DOCK-07 | On a fresh volume, connect to PostgreSQL as `API_DB_USER` with `API_DB_PASSWORD` | Login succeeds; the role has no superuser or DDL rights (DB-02) |
| DOCK-08 | From the HR SPA (`http://localhost:3001`), call the API running in Compose | CORS preflight succeeds; response carries `Access-Control-Allow-Origin: http://localhost:3001` |
| DOCK-09 | `docker compose up` with `securehub-api/.env` missing | Compose fails with an "env file not found" error |

## 10. References

- [Docker Compose documentation](https://docs.docker.com/compose/)
- [Docker: Variable interpolation in Compose files](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/)
- [Docker Official Image: postgres](https://hub.docker.com/_/postgres)
- [Microsoft: Containerize a .NET app](https://learn.microsoft.com/dotnet/core/docker/build-container)
- [Microsoft: .NET container images and non-root users](https://learn.microsoft.com/dotnet/core/docker/container-images)
- [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)

## Related Documents

- Previous: [Development Environment](development-environment.md)
- Next: [Database Architecture](database-architecture.md)
- [Deployment](deployment.md)
