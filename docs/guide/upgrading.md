# Upgrading, Updates & Rollback

For complete backup, automation, and from-scratch restore procedures (including expected timings and verification steps), see the dedicated [Backup & Restore](/guide/backup-and-restore) guide.

## Pre-Upgrade Backup (Database + Storage + `.env`)

A complete Oryven backup consists of **three** items:

1. **PostgreSQL database dump** (`oryven_postgres`)
2. **`storage-data` volume** (installed plugins in `/var/lib/oryven/plugins/`)
3. **`.env` file** (passwords, TMDB key, OIDC/VAPID config)

### Create a Full Backup

```bash
mkdir -p backups

# 1. PostgreSQL dump
docker compose -f docker-compose.prod.yml exec -T oryven_postgres \
  pg_dump -U "${POSTGRES_USER:-oryven}" -d "${POSTGRES_DB:-oryven}" --clean --if-exists \
  > backups/oryven-db-$(date +%Y%m%d-%H%M%S).sql

# 2. Storage volume (installed plugins)
docker compose -f docker-compose.prod.yml exec -T oryven_api \
  tar -czf - -C /var/lib/oryven . \
  > backups/oryven-storage-$(date +%Y%m%d-%H%M%S).tar.gz

# 3. Copy .env securely (store encrypted / off-host)
cp .env backups/.env.backup
```

### Restore from Backup

1. Stop `oryven_api`, `oryven_worker`, and `oryven_web` while keeping `oryven_postgres` running:

```bash
docker compose -f docker-compose.prod.yml stop oryven_web oryven_api oryven_worker
```

2. Restore the PostgreSQL dump:

```bash
cat backups/oryven-db-YYYYMMDD-HHMMSS.sql | \
  docker compose -f docker-compose.prod.yml exec -T oryven_postgres \
  psql -U "${POSTGRES_USER:-oryven}" -d "${POSTGRES_DB:-oryven}"
```

3. Restore the `storage-data` archive:

```bash
cat backups/oryven-storage-YYYYMMDD-HHMMSS.tar.gz | \
  docker compose -f docker-compose.prod.yml run --rm -T --no-deps oryven_api \
  tar -xzf - -C /var/lib/oryven
```

4. Restart the full stack:

```bash
docker compose -f docker-compose.prod.yml up -d
```

---

## In-App Core Update System

Administrators can monitor and trigger Oryven core updates from **Admin → System → Updates**:

- **Automatic Release Checks**: Oryven checks GitHub Releases (`ORYVEN_UPDATES_REPO`, default `nloreee/oryven`) on a configurable interval (default **24 hours**) and caches release notes/changelogs locally.
- **Changelog Preview**: Available releases display their full changelog and explicitly flag **major or breaking upgrades**.
- **Webhook-Triggered Updates**: If `ORYVEN_AUTO_UPDATE_WEBHOOK_URL` (and optional `ORYVEN_AUTO_UPDATE_WEBHOOK_TOKEN`) is configured, admins can trigger a deployment webhook directly from the UI.
- **Opt-In Auto-Update**: Administrators can opt in to automatic non-breaking updates within a configurable UTC maintenance window. **Major/breaking releases always require explicit administrator confirmation** and are never auto-applied.

## Manual Docker Compose Upgrade

1. Take a full backup (above).
2. Update `ORYVEN_VERSION` in `.env` (for example `ORYVEN_VERSION=1.2.4`).
3. Pull the new images and recreate the stack:

```bash
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d
```

`oryven_migrate` automatically runs any pending SQL migrations before `oryven_api` and `oryven_worker` start (no new migrations from `v1.2.2` / `v1.2.3`, `0047` when upgrading from `v1.2.1`, `0046`–`0047` when upgrading from `v1.2.0`, or `0034` through `0047` when upgrading from `v1.1.0`).

::: tip Upgrading from `v1.2.2` / `v1.2.3` to `v1.2.4`
No new database migrations are required when upgrading from `v1.2.2` or `v1.2.3` to `v1.2.4`. Taking a PostgreSQL backup before upgrading is still recommended.
:::

::: tip Upgrading from `v1.2.1` to `v1.2.2`+
Migration `0047_fix_rls_bypass_value.sql` aligns the PostgreSQL RLS bypass policies on `user_notifications` and `user_tv_ignores` (`app.bypass_rls = 'on'`) so background worker reminder delivery and social notifications succeed under the non-superuser `oryven_app` role. No data is mutated; taking a PostgreSQL backup before upgrading is still recommended.
:::

::: warning Upgrading from `v1.2.0` to `v1.2.1`+ — Mandatory PostgreSQL Backup
Migration `0046_unify_follow_friendships.sql` migrates existing accepted friendships (`user_friendships`) into bidirectional accepted follows (`user_follows`), converts pending friend requests into unidirectional follows (honoring `require_follow_approval`), and sets `user_privacy_settings.auto_publish_activity` default to `true`.

Always take a full PostgreSQL backup before upgrading—rolling back to `v1.2.0` requires restoring from that backup.
:::

Oryven v1.2.4 is the current release. Review its release notes before upgrading and keep the full backup until the new stack is healthy.

## Realistic Rollback

Drizzle SQL migrations in Oryven are **forward-only**: simply reverting `ORYVEN_VERSION` to an older image tag without restoring the database can fail if the newer version added or modified tables, columns, or RLS policies.

To roll back safely:

1. Stop the application containers (**never pass `-v`**):

```bash
docker compose -f docker-compose.prod.yml stop oryven_web oryven_api oryven_worker
```

2. Restore the PostgreSQL backup taken before the upgrade (and `storage-data` if plugins or uploads changed) following [Backup & Restore](/guide/backup-and-restore).
3. Revert `ORYVEN_VERSION` in `.env` to the previous release tag.
4. Start the previous stack (`docker compose -f docker-compose.prod.yml up -d`) and verify `/health`, `/ready`, and `/api/v1/system`.

## Plugin Updates

GitHub-installed plugins support built-in update checking in **Admin → Plugins**:

- Automatic checks run on the schedule configured in **Admin → Plugins → GitHub Connection & Auto-Updates** (default every 6 hours, configurable via UI or `PLUGIN_UPDATE_CHECK_INTERVAL_MINUTES`).
- When updates are available, admins see a count badge on the **Admin** navigation item and an in-app notification.
- Clicking **Changelog** or **Update now** displays the plugin's release notes (from `CHANGELOG.md`, manifest, or GitHub Releases) **before** applying the update, alongside a direct link to the plugin repository.
- If an updated plugin requests new permissions, Oryven pauses activation until an admin explicitly re-approves them.
