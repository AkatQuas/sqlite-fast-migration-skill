# sqlite-fast-migration-skill 使用示例

## 场景1：将线上分析库迁移到本地做离线分析

某产品线上有个 `analytics.db` 3.4GB，含大量索引。需要拉到本地做数据探查。

```bash
# 1. 远程 dump + 压缩
ssh ops@prod-server "sqlite3 /data/analytics.db .dump | gzip -c > /tmp/analytics.db.txt.gz"

# 2. 本地拉取（压缩后仅 240MB，14 倍压缩）
rsync --progress ops@prod-server:/tmp/analytics.db.txt.gz ~/analytics/

# 3. 清理远端临时文件
ssh ops@prod-server "rm /tmp/analytics.db.txt.gz"

# 4. 本地解压
cd ~/analytics && gunzip analytics.db.txt.gz

# 5. 重建数据库
cat analytics.db.txt | sqlite3 analytics_local.db

# 6. 验证
sqlite3 analytics_local.db "SELECT COUNT(*) FROM users;"

# 7. 清理
rm analytics.db.txt
```

## 场景2：定时备份远程 SQLite 数据库

用 SSH + cron 实现每日增量迁移逻辑（全量快照备份）：

```bash
#!/bin/bash
# /usr/local/bin/backup-sqlite.sh
set -euo pipefail

REMOTE="ops@prod-server"
REMOTE_PATH="/data/production.db"
BACKUP_DIR="/var/backups/sqlite"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"

# 远程 dump + 压缩
ssh "$REMOTE" "sqlite3 $REMOTE_PATH .dump | gzip -c > /tmp/production-${DATE}.db.txt.gz"

# 拉到本地
rsync --progress "${REMOTE}:/tmp/production-${DATE}.db.txt.gz" "$BACKUP_DIR/"

# 清理远端
ssh "$REMOTE" "rm /tmp/production-${DATE}.db.txt.gz"

# 重建并校验
cd "$BACKUP_DIR"
gunzip "production-${DATE}.db.txt.gz"
cat "production-${DATE}.db.txt" | sqlite3 "production-${DATE}.db"

# 简单校验：对比行数（需源库无写入）
REMOTE_ROWS=$(ssh "$REMOTE" "sqlite3 $REMOTE_PATH 'SELECT COUNT(*) FROM users;'")
LOCAL_ROWS=$(sqlite3 "${BACKUP_DIR}/production-${DATE}.db" "SELECT COUNT(*) FROM users;")

if [ "$REMOTE_ROWS" = "$LOCAL_ROWS" ]; then
  echo "[OK] 备份校验通过：users 表 $LOCAL_ROWS 行"
else
  echo "[WARN] 行数不一致：远程 $REMOTE_ROWS / 本地 $LOCAL_ROWS"
fi

# 清理临时文本
rm "${BACKUP_DIR}/production-${DATE}.db.txt"
```

## 场景3：从损坏恢复——当直拷拿到 malformed 文件时

如果已经 rsync 拿到一个 `database disk image is malformed` 的坏库：

```bash
# 尝试 dump（如果损坏不严重还可能读出数据）
sqlite3 malformed.db .dump > rescued_data.txt

# 从转储重建新鲜库
cat rescued_data.txt | sqlite3 rescued.db

# 验证
sqlite3 rescued.db "PRAGMA integrity_check;"
# 输出应为: ok
```

## 效果对比

| 指标 | rsync 直拷 3.4GB .db | dump+gzip 方案（240MB） |
|------|----------------------|------------------------|
| 传输量 | 3.4 GB | 240 MB |
| 传输时间（50Mb 带宽） | ~9.3 分钟 | ~40 秒 |
| 数据一致性风险 | 高（版本混杂易损坏） | 无（静态快照） |
| 源库可用性影响 | 低 | 低（dump 期间锁定极短） |
