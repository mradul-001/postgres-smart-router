# Postgres smart router

A PostgreSQL extension that keeps a local cache of tables from a remote server. You query the local server as usual and the extension decides what to fetch.

- **Reads:** the first `SELECT` on a table copies it from the remote. Later reads use the local copy.
- **Writes:** `INSERT`, `UPDATE` and `DELETE` run on the remote first, then locally.
- **Eviction:** the cache holds five tables. When it is full, the least recently used one is dropped.
- **Large joins:** a join over more than five tables runs on the remote. The rows are saved in a temp table, `_sr_remote_result`.

At startup a background worker copies the table definitions from the remote.

## Where the code is

| Path | What it is |
|---|---|
| [`dbis-project/contrib/smart_router`](dbis-project/contrib/smart_router) | The extension, in C |
| [`pg_custom_dashboard`](pg_custom_dashboard) | React dashboard and Express API for running queries |

The rest of `dbis-project` is the PostgreSQL 19 development source.

## Run it

The database user is hard-coded as `mradul`. Change it to your own username in `smart_router.c` and `server.js` first.

```bash
./setup.sh
```

This builds Postgres, then starts a remote server on port 6000 and a local one on port 6001. Start the API and the dashboard in two terminals:

```bash
cd pg_custom_dashboard/db-middleware-api && node server.js
```

```bash
cd pg_custom_dashboard/db-dashboard && npm run dev
```
