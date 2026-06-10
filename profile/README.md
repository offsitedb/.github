<div align="center">

<a href="https://offsitedb.com"><img src="https://offsitedb.com/opengraph-image" alt="OffsiteDB — backups that prove they restore" width="640" /></a>

# OffsiteDB

**Automated, encrypted, off-site Postgres backups — that prove they restore.**

[![Website](https://img.shields.io/badge/website-offsitedb.com-c6f53e?style=flat-square)](https://offsitedb.com)
[![Security](https://img.shields.io/badge/security-posture-1b241c?style=flat-square)](https://offsitedb.com/security)
[![Postgres](https://img.shields.io/badge/Postgres-12_→_17-336791?style=flat-square&logo=postgresql&logoColor=white)](https://offsitedb.com)

</div>

---

Most backup tools stop at *"file uploaded."* OffsiteDB restores every snapshot into a real
Postgres cluster, counts the tables and rows, and writes it down — so when the bad day comes,
you run a command you've already watched succeed hundreds of times.

- **Restore-drilled** — `initdb → pg_restore → row counts → teardown` on every snapshot.
- **In a bucket you own** — your S3 or R2, encrypted before it leaves the worker. We never hold the only copy.
- **Works with any Postgres** — Supabase, Neon, Railway, Render, Fly.io, RDS, or any `postgres://` URL.
- **The audit answer** — a monthly Restore Drill Report with tested restore times you can forward to a security questionnaire.

### Open source from the toolbox

| Repo | What it does |
|------|--------------|
| [**checkpoint**](https://github.com/offsitedb/checkpoint) | GitHub Action that seals a restore-drilled snapshot before your migrations run — so the migration that goes wrong is the one you can undo. |

```yaml
- uses: offsitedb/checkpoint@v1
  with:
    api-key: ${{ secrets.OFFSITEDB_API_KEY }}
    database: prod-api
- run: npm run migrate
```

---

<div align="center">

**[offsitedb.com](https://offsitedb.com)** · [Security](https://offsitedb.com/security) · [Privacy](https://offsitedb.com/privacy) · [support@offsitedb.com](mailto:support@offsitedb.com)

<sub>Built and operated by Tyler Ardissono · Panhandle Tech Net</sub>

</div>
