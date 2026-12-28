# Troubleshooting

Quick diagnostics for the most common self-hosting issues when running Oryven with Docker Compose (`docker-compose.prod.yml`).

---

## 1. First Boot & Setup Issues

### Cannot find the one-time setup token

If `ORYVEN_SETUP_TOKEN` is left empty in `.env`, `oryven_api` auto-generates a cryptographic token into `/var/lib/oryven/setup-token.txt` (never printed to container logs).

Read it from the API container:

```bash
docker compose -f docker-compose.prod.yml exec oryven_api cat /var/lib/oryven/setup-token.txt
```

If you pre-seed `ORYVEN_SETUP_TOKEN` in `.env`, it must be **at least 24 characters long**.

### Login returns `403 FORBIDDEN` on a fresh instance

A fresh instance starts in `UNINITIALIZED` state. Standard login routes are blocked until you complete first-admin bootstrap at `http://localhost:8080/setup` (or `${APP_URL}/setup`).

### Signed in, then immediately logged out over plain HTTP (LAN IP)

In Docker (`NODE_ENV=production`), `SESSION_COOKIE_SECURE` defaults to `true`, so browsers do not send the session cookie over plain `http://` (except `http://localhost`).

- **Recommended:** Serve Oryven over HTTPS behind a [Reverse Proxy](/guide/reverse-proxy).
- **LAN-only HTTP workaround:** Set `SESSION_COOKIE_SECURE=false` in `.env`, set `APP_URL` and `CORS_ORIGIN` to the exact `http://<lan-ip>:8080` URL, and run `docker compose -f docker-compose.prod.yml up -d`.

### Movie/TV search returns `503 Service Unavailable`

`TMDB_API_KEY` is missing or empty in `.env`. Add a free [TMDB v3 API key or v4 Read Access Token](https://www.themoviedb.org/settings/api) and recreate `oryven_api`:

```bash
docker compose -f docker-compose.prod.yml up -d oryven_api
```

---

## 2. Volume Permissions

### `EACCES: permission denied` on `/var/lib/oryven`

Both `oryven_api` and `oryven_worker` run as the non-root Alpine user `oryven`.

- **Named Docker volumes** (`storage-data:/var/lib/oryven`, default in `docker-compose.prod.yml`) inherit container ownership automatically.
- **Host bind mounts** (e.g. `./storage:/var/lib/oryven` or NAS folders) may be owned by `root:root` on the host. Check the container UID/GID and adjust ownership:

```bash
# Inspect UID:GID inside the image
docker compose -f docker-compose.prod.yml exec oryven_api id

# Apply matching ownership on the host directory (replace UID:GID if different)
sudo chown -R 100:101 /path/to/oryven/storage
```

### PostgreSQL fails to start on a bind mount

`postgres:18-alpine` runs as `postgres` (UID `70` on Alpine) and expects `/var/lib/postgresql` to be writable by that user. Avoid mounting PostgreSQL data on network shares (NFS/SMB); use a local filesystem path or the default named Docker volume `postgres-data`.

---

## 3. Port Already in Use

If `docker compose up -d` fails with `Bind for 127.0.0.1:8080 failed: port is already allocated`:

1. Identify the process using port `8080`:
   ```bash
   # Linux
   sudo ss -tulpn | grep :8080

   # macOS
   lsof -i :8080
   ```
2. Change `ORYVEN_PORT` in `.env` (for example `ORYVEN_PORT=8085`), update `APP_URL` and `CORS_ORIGIN` to match, and restart:
   ```bash
   docker compose -f docker-compose.prod.yml up -d
   ```

---

## 4. Logs & Health Endpoints to Check

Check overall service status first:

```bash
docker compose -f docker-compose.prod.yml ps
```

| Service | Command | What to Look For |
| --- | --- | --- |
| **Migrations** | `docker compose -f docker-compose.prod.yml logs oryven_migrate` | Must exit with code `0`. Credential mismatches or SQL errors appear here first. |
| **PostgreSQL** | `docker compose -f docker-compose.prod.yml logs --tail=100 oryven_postgres` | Startup errors, disk full, or authentication failures for `oryven` / `oryven_app`. |
| **API** | `docker compose -f docker-compose.prod.yml logs --tail=100 oryven_api` | Zod env validation errors on startup, TMDB timeouts, OIDC discovery failures, or RLS errors. |
| **Worker** | `docker compose -f docker-compose.prod.yml logs --tail=100 oryven_worker` | Reminder delivery, Web Push/SMTP errors, or background job failures. |
| **Web (Nginx)** | `docker compose -f docker-compose.prod.yml logs --tail=100 oryven_web` | `502 Bad Gateway` (means `oryven_api` is unhealthy or unreachable on `oryven_internal`). |

Verify health and readiness endpoints:

```bash
curl -i http://127.0.0.1:8080/health
curl -i http://127.0.0.1:8080/ready
curl -i http://127.0.0.1:8080/api/v1/system
```

Temporarily raise verbosity by setting `LOG_LEVEL=debug` in `.env` and restarting `oryven_api` / `oryven_worker`.
