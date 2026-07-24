---
name: sqlite-fast-migration-skill
version: 1.0.0
author: AkatQuas
description: 利用 SQLite dump + gzip 压缩传输 + 本地重建，解决 GB 级 SQLite 数据库跨机器迁移时的传输慢、文件损坏问题。
tags: ['sqlite', 'database', 'migration', 'backup', 'devops']
category: Database
license: MIT
icon: ./assets/icon.svg
requires:
  - Cline >= 0.3.0
  - Cursor Agent
---

# SQLite 大数据库跨机器高速迁移（sqlite-fast-migration）

> **替代 rsync 直拷 .db 的方案**：利用 SQLite 内建 dump + gzip 压缩传输 + 本地重建，解决 GB 级 SQLite 数据库跨机器迁移时的传输慢、文件损坏问题。

## When to Use

需要将远程服务器上的大型 SQLite 数据库（数百 MB ~ GB 级）迁移、备份或拷贝到本地时。尤其适用于：

- 数据库带大量索引导致 `.db` 文件虚胖
- 源数据库在传输过程中持续写入（有损坏风险）
- 带宽有限或弱网环境
- 原 rsync 直拷报 `database disk image is malformed` 或速度极慢

小库（~250MB 以内）直接 rsync 即可，无需此方案。

## Problem

传统方案直接使用 `rsync` 拷贝完整的 `.db` 文件，存在两大痛点：

1. **传输效率极低**——SQLite 为优化查询性能包含大量索引，索引是数据的冗余副本。直拷 `.db` 会重复传输大量冗余索引数据。部分数据库单个索引即可占用磁盘总容量 50%，导致传输带宽严重浪费。

2. **文件易损坏**——大数据库拷贝耗时久，传输过程中远程源库持续更新。rsync 逐段拷贝时会出现「文件前半段为旧数据、后半段为新数据」的版本混杂问题，最终生成损坏数据库文件，报错 `database disk image is malformed`。

## Solution

放弃直接传输二进制 `.db` 文件，采用 **SQL 文本转储 + 压缩传输 + 本地重建** 的三阶段方案：

| 阶段 | 做什么 | 为什么 |
|------|--------|--------|
| **去冗余转储** | `sqlite3 .dump` 将二进制库转为 SQL 文本脚本 | 索引降为单行 `CREATE INDEX` 语句，不传冗余索引实体的数据 |
| **高倍率压缩** | gzip 压缩 SQL 文本 | SQL 文本重复性极强，压缩比极高 |
| **静态快照传输** | 传输固定文本文件 | 不受源库实时更新影响，杜绝版本混杂 |
| **本地完整重建** | `sqlite3` 执行 SQL 脚本 | 自动还原数据表、重建所有索引 |

### 效果量化（官方实测，3.4 GB 生产库）

| 文件类型 | 磁盘占用 | 说明 |
|----------|----------|------|
| 原始 SQLite .db | 3.4 GB | 含大量索引冗余二进制数据 |
| SQLite dump 纯文本 | 1.3 GB | 仅存业务数据，索引降为创建语句 |
| gzip 压缩后 | **240 MB** | 较原文件压缩 **14 倍** |

## Procedure

完整 6 步标准流水线：

```bash
# ── 1. 远程服务器：导出数据库并压缩 ──
ssh username@server "sqlite3 my_remote_database.db .dump | gzip -c > my_remote_database.db.txt.gz"

# ── 2. 本地拉取压缩小包 ──
rsync --progress username@server:my_remote_database.db.txt.gz my_local_database.db.txt.gz

# ── 3. 清理服务端临时文件 ──
ssh username@server "rm my_remote_database.db.txt.gz"

# ── 4. 本地解压 ──
gunzip my_local_database.db.txt.gz

# ── 5. 从 SQL 文本重建完整数据库（自动建表+插数据+建索引）──
cat my_local_database.db.txt | sqlite3 my_local_database.db

# ── 6. 清理本地临时文本文件 ──
rm my_local_database.db.txt
```

### 快捷单步命令

如果只需要导出+压缩（后续手动处理）：

```bash
sqlite3 explorer.db .dump | gzip -c > explorer.db.txt.gz
```

如果只需要从本地 SQL 文本重建：

```bash
cat my_local_database.db.txt | sqlite3 my_reconstructed_database.db
```

### 拒绝过的方案（反面教材）

```bash
# 不要这样做——大文件慢且易损坏
rsync --progress username@server:my_remote_database.db my_local_database.db
```

## Pitfalls

- **索引冗余是 .db 虚胖主因**——dump 方案将索引降为单行 `CREATE INDEX`，传输体积可压缩 14 倍，务必先 dump 再传输，不要直拷 .db。
- **dump 是静态快照**——导出的是转储时刻的快照，不受源库后续写入影响，彻底杜绝 rsync 的版本混杂损坏问题。
- **高并发写入需注意锁**——源库在大并发写入时，dump 可能因数据库锁定而等待。建议在业务低峰期操作，或先对源库做 `.backup` 再 dump 备份文件。
- **重建阶段有本地开销**——本地需要重新生成所有索引，会消耗少量 CPU 和磁盘 IO。但相比网络传输耗时，这点开销可忽略。
- **临时文件务必清理**——`*.txt.gz` / `*.txt` 生成后记得删，避免服务器和本地磁盘残留冗余。
- **零依赖**——全程只需 `sqlite3` CLI 和标准压缩工具（gzip/gunzip），无需额外插件、服务或框架。

## Verification

迁移完成后检查以下几点：

1. 本地数据库打开无 `database disk image is malformed` 报错
2. 本地数据库可正常查询，数据行数、表结构、索引与远程源库完全一致
3. 同等网络环境下，整体迁移耗时显著短于 rsync 直拷 .db 文件
4. 服务器和本地均无残留的 `*.txt.gz` / `*.txt` 临时文件

## References

- [A faster way to copy SQLite databases between computers](https://alexwlchan.net/2025/copying-sqlite-databases/) — 本文案的技术源头
- [SQLite CLI documentation (.dump command)](https://www.sqlite.org/cli.html)

## License

MIT
