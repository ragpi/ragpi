# Deploy Ragpi on Floo

[Floo](https://getfloo.com) is a platform for building and running production
web apps with your agent: hosting, managed Postgres, sign-in, scheduled jobs,
and storage, managed through its API and remote MCP server. This guide maps
the services in `docker-compose.prod.yml` onto Floo, so you do not have to
run the API, the Celery worker, or Postgres yourself.

| `docker-compose.prod.yml` service | On Floo |
| --- | --- |
| `api` | A Floo app built from the repo `Dockerfile` (its default command already runs `fastapi run src/main.py --host 0.0.0.0 --port ${PORT}`) |
| `task-worker` | A second Floo service from the same image, with the worker command below |
| `postgres` (`pgvector/pgvector:pg17`) | Floo managed Postgres, passed to both services as `POSTGRES_URL` |
| `redis` | Still external: point `REDIS_URL` at a managed Redis instance (see below) |

The optional `discord`, `slack`, and `recaptcha-gateway` profile services are
not covered here; if you run them, set their `RAGPI_BASE_URL` to the deployed
API URL instead of `http://api:8000`.

## 1. Connect your agent to Floo

Add the Floo remote MCP server to your agent's MCP configuration (Streamable
HTTP; sign in with OAuth, or send your Floo API key as a Bearer token):

```json
{
  "mcpServers": {
    "floo": {
      "type": "http",
      "url": "https://api.getfloo.com/mcp",
      "headers": {
        "Authorization": "Bearer ${FLOO_KEY}"
      }
    }
  }
}
```

See the [Floo MCP docs](https://getfloo.com/docs/guides/mcp) for setup
details. Floo offers a 7-day free trial.

## 2. Provision Postgres and Redis

1. Create a managed Postgres database on Floo and note its connection string.
   Ragpi's startup preflight runs `CREATE EXTENSION IF NOT EXISTS vector`
   itself, so the database only needs pgvector available. If you use an
   embedding model above 2000 dimensions (for example
   `text-embedding-3-large` at 3072), the pgvector extension must be
   0.8.2 or newer, as noted in the README.
2. Ragpi uses Redis as the Celery broker and result backend, which Floo does
   not provide. Create a managed Redis instance with any provider and note
   its `redis://` (or `rediss://`) URL. Both services below must use the
   same `REDIS_URL`.

## 3. Deploy the API and the worker

Ask your agent to create two services from this repository's `Dockerfile`,
or create them in Floo directly:

- **API**: use the image's default command. It binds `0.0.0.0:${PORT}`
  (`PORT` defaults to `8000` in the `Dockerfile`).
- **Worker**: override the command with the same one used by the
  `task-worker` service in `docker-compose.prod.yml`:

  ```bash
  celery --app=src.celery.celery_app worker --concurrency=2 --max-tasks-per-child=1 --loglevel=INFO
  ```

Set the same environment on both services. Store secrets as Floo secrets,
not in the repo:

```bash
# Required
OPENAI_API_KEY=sk-...            # or configure another provider, see docs.ragpi.io/providers/overview
POSTGRES_URL=postgresql://<user>:<password>@<host>:5432/<database>
REDIS_URL=redis://<host>:6379

# Recommended in production
RAGPI_API_KEY=<a long random value>

# Defaults are already correct for this setup; set only to override
DOCUMENT_STORE_BACKEND=postgres
SOURCE_METADATA_BACKEND=postgres
```

`POSTGRES_URL` replaces the Compose-internal
`postgresql://...@postgres:5432/ragpi` value, and `REDIS_URL` replaces
`redis://redis:6379`. Everything else from `.env.example` and `src/config.py`
(provider, model, and embedding settings) works unchanged. Keep
`EMBEDDING_MODEL` and `EMBEDDING_DIMENSIONS` consistent across both services
and across redeploys: changing them requires re-embedding, as described in
the README.

## 4. Verify

Once both services are deployed, check the API's health endpoint, which
reports the API, Redis, Postgres, and worker status:

```bash
curl https://<your-floo-app-url>/healthcheck
```

Then create a source through the [`/sources`](https://docs.ragpi.io/api)
endpoint as in the README example workflow, and confirm the sync task
completes through `/tasks`. If the worker does not pick up tasks, check that
both services share the same `REDIS_URL` and that the worker service is
running the Celery command above rather than the image's default API command.
