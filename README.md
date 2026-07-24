# SQLite Fast Migration Skill

[![Skill Registry](https://img.shields.io/badge/skill-registry-blue)](https://skills.sh)

> **SQLite 大数据库跨机器高速迁移** — 利用 SQLite 内建 dump + gzip 压缩传输 + 本地重建，替代 rsync 直拷，解决 GB 级数据库传输慢、文件易损坏的问题。

## ✨ 功能特性

- 🚀 **极致压缩** — 剥离索引冗余，实测 3.4GB → 240MB，压缩**14 倍**
- 🔒 **数据一致** — dump 产生静态快照，杜绝传输过程中写损坏
- 🛠️ **零依赖** — 仅需 `sqlite3` CLI + gzip，无需额外插件或服务
- 📋 **完整重建** — 本地自动建表 + 插数据 + 建索引，与源库完全一致
- 🔄 **全量快照备份** — 适合定时任务做远程 SQLite 备份

## 📦 安装方式

### 方式一：gh skill（推荐）

```bash
gh skill install AkatQuas/sqlite-fast-migration-skill sqlite-fast-migration-skill
```

### 方式二：npx skills

```bash
npx skills add AkatQuas/sqlite-fast-migration-skill
```

### 方式三：手动克隆

```bash
git clone https://github.com/AkatQuas/sqlite-fast-migration-skill.git
```

## 🚀 快速使用

```bash
# 远程 dump + 压缩 → 拉取 → 重建
ssh user@server "sqlite3 my.db .dump | gzip -c > my.db.txt.gz"
rsync user@server:my.db.txt.gz .
gunzip my.db.txt.gz
cat my.db.txt | sqlite3 my.db
rm my.db.txt
```

完整用法及 3 个实战场景（线上分析库迁移、定时备份、损坏恢复）见 [`examples/demo-usage.md`](./examples/demo-usage.md)。

## 📌 兼容平台

- Cline
- Cursor Agent
- Claude Code
- Windsurf
- OpenClaw
- 任何兼容 Agent Skills 规范的平台

## 📄 License

[MIT](./LICENSE)

## 📖 参考

- [A faster way to copy SQLite databases between computers](https://alexwlchan.net/2025/copying-sqlite-databases/)
- [SQLite CLI documentation](https://www.sqlite.org/cli.html)
