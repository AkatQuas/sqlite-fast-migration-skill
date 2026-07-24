# sqlite-fast-migration-skill Usage Examples

## Scenario 1: Migrate a production analytics database to local for offline analysis

A product has `analytics.db` at 3.4 GB with many indexes. Need to pull it locally for data exploration.

```bash
# 1. Remote dump + compress
ssh ops@prod-server "sqlite3 /data/analytics.db .dump | gzip -c > /tmp/analytics.db.txt.gz"

# 2. Pull locally (compressed to just 240 MB — 14× smaller)
rsync --progress ops@prod-server:/tmp/analytics.db.txt.gz ~/analytics/

# 3. Clean up remote temp file
ssh ops@prod-server "rm /tmp/analytics.db.txt.gz"

# 4. Decompress locally
cd ~/analytics && gunzip analytics.db.txt.gz

# 5. Rebuild database
cat analytics.db.txt | sqlite3 analytics_local.db

# 6. Verify
sqlite3 analytics_local.db "SELECT COUNT(*) FROM users;"

# 7. Clean up
rm analytics.db.txt
```

## Scenario 2: Scheduled remote SQLite backup via cron

Use SSH + cron for daily full-snapshot backups:

```bash
#!/bin/bash
# /usr/local/bin/backup-sqlite.sh
set -euo pipefail

REMOTE="ops@prod-server"
REMOTE_PATH="/data/production.db"
BACKUP_DIR="/var/backups/sqlite"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"

# Remote dump + compress
ssh "$REMOTE" "sqlite3 $REMOTE_PATH .dump | gzip -c > /tmp/production-${DATE}.db.txt.gz"

# Pull compressed package
rsync --progress "${REMOTE}:/tmp/production-${DATE}.db.txt.gz" "$BACKUP_DIR/"

# Clean up remote
ssh "$REMOTE" "rm /tmp/production-${DATE}.db.txt.gz"

# Rebuild and verify
cd "$BACKUP_DIR"
gunzip "production-${DATE}.db.txt.gz"
cat "production-${DATE}.db.txt" | sqlite3 "production-${DATE}.db"

# Simple validation: compare row counts (assumes no writes during backup)
REMOTE_ROWS=$(ssh "$REMOTE" "sqlite3 $REMOTE_PATH 'SELECT COUNT(*) FROM users;'")
LOCAL_ROWS=$(sqlite3 "${BACKUP_DIR}/production-${DATE}.db" "SELECT COUNT(*) FROM users;")

if [ "$REMOTE_ROWS" = "$LOCAL_ROWS" ]; then
  echo "[OK] Backup verified: users table has $LOCAL_ROWS rows"
else
  echo "[WARN] Row count mismatch: remote $REMOTE_ROWS / local $LOCAL_ROWS"
fi

# Clean up temp text file
rm "${BACKUP_DIR}/production-${DATE}.db.txt"
```

## Scenario 3: Recover from a corrupted file (already got a malformed .db)

If you already have a `database disk image is malformed` .db from a failed rsync:

```bash
# Try to dump data (may still work if corruption is not severe)
sqlite3 malformed.db .dump > rescued_data.txt

# Rebuild a fresh database from the dump
cat rescued_data.txt | sqlite3 rescued.db

# Verify integrity
sqlite3 rescued.db "PRAGMA integrity_check;"
# Expected output: ok
```

## Performance Comparison

| Metric | rsync direct copy (3.4 GB .db) | dump+gzip (240 MB) |
|--------|--------------------------------|---------------------|
| Data transferred | 3.4 GB | 240 MB |
| Transfer time (50 Mbps) | ~9.3 min | ~40 sec |
| Data consistency risk | High (version mixing) | None (static snapshot) |
| Source DB availability impact | Low | Low (brief lock during dump) |