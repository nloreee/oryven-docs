# Backup & Restore

This guide covers backing up and restoring a self-hosted Oryven Docker Compose deployment (`docker-compose.prod.yml`) from scratch.

## What Needs to Be Backed Up

Oryven stores all persistent state in **two Docker volumes** plus your **`.env`** file:

| Asset | Docker Volume / Path | Contents |
| --- | --- | --- |
| **PostgreSQL 18 database** | `postgres-data` (`/var/lib/postgresql` in `oryven_postgres`) | Users, libraries, watch history, collections, reviews, reminders, plugin state, audit logs, and RLS policies. |
| **Application storage** | `storage-data` (`/var/lib/oryven` in `oryven_api` and `oryven_worker`) | Uploaded avatars, installed plugin bundles, and instance runtime files (`setup-token.txt` while uninitialized). |
| **Configuration** | `.env` (on the host) | Database credentials, `TMDB_API_KEY`, `APP_URL`, `CORS_ORIGIN`, `OIDC_*`, and `ORYVEN_VERSION`. |

::: warning Never copy raw PostgreSQL files while running
Always use `pg_dump` for logical, consistent PostgreSQL backups instead of copying `/var/lib/postgresql` live.
:::

---

## 1. Backing Up PostgreSQL

### Option A — Built-in Backup Script (Recommended)

Oryven ships with `infrastructure/scripts/backup-db.sh`, which creates a gzip-compressed logical SQL dump (`--clean --if-exists --no-owner --no-privileges`) and prunes old backups:

```bash
# Usage: ./infrastructure/scripts/backup-db.sh [output_dir] [retention_days]
./infrastructure/scripts/backup-db.sh ./backups 14
```

Override defaults if you customized container or database names:

```bash
ORYVEN_POSTGRES_CONTAINER=oryven_postgres \
POSTGRES_USER=oryven \
POSTGRES_DB=oryven \
./infrastructure/scripts/backup-db.sh ./backups 30
```

### Option B — Direct `pg_dump` Command

```bash
mkdir -p ./backups
docker exec oryven_postgres \
  pg_dump -U "${POSTGRES_USER:-oryven}" -d "${POSTGRES_DB:-oryven}" \
  --clean --if-exists --no-owner --no-privileges \
  | gzip -9 > "./backups/oryven-$(date -u +%Y%m%dT%H%M%SZ).sql.gz"
```

---

## 2. Backing Up the Storage Volume (`storage-data`)

Archive `/var/lib/oryven` from the running `oryven_api` container:

```bash
docker compose -f docker-compose.prod.yml exec -T oryven_api \
  tar -czf - -C /var/lib/oryven . \
  > "./backups/oryven-storage-$(date -u +%Y%m%dT%H%M%SZ).tar.gz"
```

Store a copy of your `.env` file in an encrypted location (such as a password manager or encrypted off-site backup). Never commit `.env` to Git.

---

## 3. Automating Daily Backups (Cron)

Example daily cron job at 03:30 UTC keeping 14 days of compressed PostgreSQL dumps:

```cron
30 3 * * * cd /opt/oryven && ./infrastructure/scripts/backup-db.sh /opt/oryven/backups 14 >> /var/log/oryven-backup.log 2>&1
```

Replicate `./backups/` off-host (e.g. Restic, Borg, rclone, or NAS replication) so a single disk failure cannot wipe both live data and backups.

---

## 4. Complete Restore From Scratch

Use this procedure to recover on a brand-new host or after wiping volumes.

### Step 1 — Prepare Compose & `.env`

Place `docker-compose.prod.yml` and your backed-up `.env` in your target directory, matching the `ORYVEN_VERSION` that produced the backup.

### Step 2 — Start Only PostgreSQL

```bash
docker compose -f docker-compose.prod.yml up -d oryven_postgres
docker compose -f docker-compose.prod.yml ps oryven_postgres
```

Wait until `oryven_postgres` reports `healthy`.

### Step 3 — Restore the PostgreSQL Dump

```bash
gunzip -c ./backups/oryven-oryven-<TIMESTAMP>.sql.gz \
  | docker exec -i oryven_postgres \
    psql -v ON_ERROR_STOP=1 -U "${POSTGRES_USER:-oryven}" -d "${POSTGRES_DB:-oryven}"
```

### Step 4 — Align Roles & Restore `storage-data`

Run `oryven_migrate` so the `oryven_app` runtime role and grants are aligned, then extract `/var/lib/oryven`:

```bash
docker compose -f docker-compose.prod.yml run --rm oryven_migrate
docker compose -f docker-compose.prod.yml up -d oryven_api
docker compose -f docker-compose.prod.yml exec -T oryven_api \
  tar -xzf - -C /var/lib/oryven \
  < ./backups/oryven-storage-<TIMESTAMP>.tar.gz
```

### Step 5 — Start the Full Stack

```bash
docker compose -f docker-compose.prod.yml up -d
```

---

## 5. Typical Timings & Post-Restore Verification

### Expected Timings

| Instance Size | `pg_dump` (gzip) | `psql` Restore | Storage Archive |
| --- | --- | --- | --- |
| Small (1–5 users, < 1,000 titles) | 1–3 seconds | 2–5 seconds | < 2 seconds |
| Medium (5–25 users, ~10,000 titles) | 5–15 seconds | 10–30 seconds | 2–10 seconds |
| Large (25+ users, 50,000+ watch events) | 15–60 seconds | 30–120 seconds | 10–30 seconds |

### Verification Checklist

1. **Container health:**
   ```bash
   docker compose -f docker-compose.prod.yml ps
   ```
   Confirm `oryven_postgres`, `oryven_api`, `oryven_worker`, and `oryven_web` are `healthy`, and `oryven_migrate` exited with code `0`.
2. **HTTP endpoints:**
   ```bash
   curl -fsS http://127.0.0.1:8080/health
   curl -fsS http://127.0.0.1:8080/ready
   curl -fsS http://127.0.0.1:8080/api/v1/system
   ```
3. **Database sanity check:**
   ```bash
   docker exec oryven_postgres psql -U "${POSTGRES_USER:-oryven}" -d "${POSTGRES_DB:-oryven}" \
     -c "SELECT status FROM instance_state; SELECT count(*) AS users FROM users; SELECT count(*) AS media FROM media_items;"
   ```
   Confirm `instance_state.status` is `INITIALIZED` and row counts match your source instance.
4. **UI check:** Sign in at `APP_URL` and confirm your library, watch history, collections, and uploaded avatars load cleanly.
