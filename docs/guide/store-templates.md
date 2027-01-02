# Self-Hosted App Store Templates

Oryven provides ready-to-use deployment templates for **Unraid**, **CasaOS / ZimaOS**, and **Umbrel** in the main repository under [`infrastructure/templates/`](https://github.com/nloreee/oryven/tree/develop/infrastructure/templates).

All templates deploy the same five-service stack aligned with `docker-compose.prod.yml`:

- `oryven_postgres` (`postgres:18-alpine`, internal only, `/var/lib/postgresql`)
- `oryven_migrate` (`ghcr.io/nloreee/oryven-api:1.2.4`, runs `bun ./dist/migrate.js` and exits `0`)
- `oryven_api` (`ghcr.io/nloreee/oryven-api:1.2.4`, internal port `3001`, `/var/lib/oryven`)
- `oryven_worker` (`ghcr.io/nloreee/oryven-worker:1.2.4`, internal port `3002`, `/var/lib/oryven`)
- `oryven_web` / `web` (`ghcr.io/nloreee/oryven-web:1.2.4`, container port `80`, default host port `8080`)

::: info Internal DNS Requirement
`oryven_web` proxies `/api/`, `/api/v1/realtime/ws`, `/health`, and `/ready` to `http://oryven_api:3001`. Keep the API service/container reachable at hostname `oryven_api` on the shared Docker network.
:::

---

## Unraid

Because Unraid Community Applications (CA) XML templates (`<Container version="2">`) define **one container per XML file**, two installation paths are supported:

1. **Docker Compose Manager (Recommended):** Install Unraid's *Docker Compose Manager* plugin and deploy `docker-compose.prod.yml` with your `.env` values as a single stack.
2. **Individual CA XML Templates (`infrastructure/templates/unraid/`):**
   - Create a shared custom Docker bridge network: `docker network create oryven_internal`.
   - Deploy `postgres:18-alpine` as `oryven_postgres` on `oryven_internal` with `/var/lib/postgresql` mapped to `/mnt/user/appdata/oryven/postgres`.
   - Import and start in order: `oryven-migrate.xml` → `oryven-api.xml` → `oryven-worker.xml` → `oryven-web.xml`.

## CasaOS / ZimaOS

File: `infrastructure/templates/casaos/docker-compose.yml` (includes `x-casaos` store metadata for `amd64` and `arm64`).

1. Open **App Store → Custom Install → Import (Docker Compose)** and paste `casaos/docker-compose.yml`.
2. Set strong `POSTGRES_PASSWORD` and `POSTGRES_APP_PASSWORD`, add your free `TMDB_API_KEY`, and update `APP_URL` / `CORS_ORIGIN`.
3. After startup, read the setup token at `/DATA/AppData/oryven/storage/setup-token.txt` and open `http://<casaos-ip>:8080/setup`.

## Umbrel

Directory: `infrastructure/templates/umbrel/oryven/` (`umbrel-app.yml` `manifestVersion: 1.1` + `docker-compose.yml` routed through Umbrel's `app_proxy` to `oryven_web_1:80`).

1. Install via a custom Umbrel Community App Store repository (or upstream `umbrel-apps` submission).
2. Retrieve the setup token at `${APP_DATA_DIR}/storage/setup-token.txt` and complete `/setup`.
3. Configure `TMDB_API_KEY` in the app environment to enable TMDB search and metadata.

---

## Next Steps

- [First-Time Setup](/guide/first-setup)
- [Reverse Proxy Setup](/guide/reverse-proxy)
- [Backup & Restore](/guide/backup-and-restore)
- [Troubleshooting](/guide/troubleshooting)
