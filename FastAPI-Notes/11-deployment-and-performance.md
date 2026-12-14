# 11. Deployment and Performance

Getting from `fastapi dev` on a laptop to a reliable production service: servers and workers, Docker, proxies, configuration, observability and performance tuning.

---

## 11.1 Development vs production servers

```bash
fastapi dev app/main.py              # reload on save, debug-friendly, binds 127.0.0.1
fastapi run app/main.py              # production defaults: no reload, binds 0.0.0.0
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

**Never use `--reload` in production**: it watches files and restarts the process, which wastes resources and isn't stable.

### Workers

A single Uvicorn process uses **one CPU core** (one event loop; the GIL limits Python threads). To use more cores, run multiple **worker processes**:

```bash
uvicorn app.main:app --workers 4            # Uvicorn manages the workers
fastapi run app/main.py --workers 4

# Classic alternative: Gunicorn as process manager with Uvicorn workers
gunicorn app.main:app -k uvicorn_worker.UvicornWorker -w 4 -b 0.0.0.0:8000 --timeout 60
```

Starting point for worker count: **number of CPU cores** (the old `2 × cores + 1` rule comes from sync WSGI servers). Measure and adjust.

Each worker is a **separate process**: separate memory, separate lifespan, separate in-memory caches, separate DB pool. Anything that must be shared (rate limits, sessions, caches, WebSocket broadcasts) needs Redis or a database.

### In containers / Kubernetes

The common advice: run **one process per container** (no `--workers`) and scale by running **more containers/pods**. Kubernetes then handles restarts, load balancing and autoscaling. Use multiple workers per container when you deploy to a single VM.

---

## 11.2 Docker

```dockerfile
# Dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Install dependencies first: this layer is cached until requirements change
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY ./app ./app

# Don't run as root
RUN useradd --create-home appuser
USER appuser

EXPOSE 8000
CMD ["fastapi", "run", "app/main.py", "--port", "8000", "--proxy-headers"]
```

With **uv** instead of pip:

```dockerfile
FROM python:3.12-slim
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project
COPY . .
RUN uv sync --frozen --no-dev
CMD ["uv", "run", "--no-sync", "fastapi", "run", "app/main.py", "--port", "8000"]
```

Good practices:
- Use the **exec form** of `CMD` (JSON array) so the process receives shutdown signals (graceful shutdown, lifespan cleanup).
- Copy dependency files before source code to maximise layer caching.
- Use a `.dockerignore` (`.venv`, `.git`, `__pycache__`, `.env`, tests).
- Never bake secrets into the image; pass them as environment variables at runtime.
- Multi-stage builds keep images small.

### docker-compose for local development

```yaml
services:
  api:
    build: .
    ports: ["8000:8000"]
    env_file: .env
    depends_on:
      db: { condition: service_healthy }
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: blog
      POSTGRES_PASSWORD: blog
      POSTGRES_DB: blog
    volumes: ["pgdata:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U blog"]
      interval: 5s
  redis:
    image: redis:7
volumes:
  pgdata:
```

---

## 11.3 Behind a reverse proxy

In production, FastAPI usually sits behind **Nginx, Traefik, Caddy, a cloud load balancer or an API gateway**, which handles:
- **HTTPS/TLS termination** (certificates, e.g. Let's Encrypt)
- Serving static files and request buffering
- Load balancing across instances
- Request size limits, timeouts, compression, sometimes rate limiting

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;

    client_max_body_size 10M;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        # WebSockets
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Two FastAPI settings matter behind a proxy:

1. **Proxy headers**: `--proxy-headers` (and `--forwarded-allow-ips`) make Uvicorn trust `X-Forwarded-For`/`X-Forwarded-Proto`, so `request.client.host` is the real client IP and generated URLs use `https`. Only trust your own proxy's IPs.
2. **`root_path`**: if the proxy serves your app under a prefix like `/api` and strips it, set `--root-path /api` (or `FastAPI(root_path="/api")`) so the docs and `url_for` generate correct URLs.

---

## 11.4 Configuration per environment

- One codebase; **configuration from environment variables** (the 12-factor app principle), validated with pydantic-settings.
- `.env` for local development only; commit a `.env.example` with dummy values, never the real `.env`.
- Secrets in the platform's secret store (AWS Secrets Manager, GCP Secret Manager, Kubernetes Secrets, Vault).
- Differences between environments: `DEBUG`, database URL, CORS origins, log level, whether `/docs` is public.

---

## 11.5 Deployment checklist

- [ ] `--reload` off, `debug=False`
- [ ] Workers / replicas sized; health and readiness endpoints
- [ ] HTTPS everywhere, HSTS header
- [ ] CORS restricted to real frontend origins
- [ ] Secrets from environment/secret manager; strong `SECRET_KEY`
- [ ] Migrations run as a deploy step (`alembic upgrade head`) before new code serves traffic
- [ ] DB connection pool sized below the DB's limit (PgBouncer if needed)
- [ ] Request body size limits and timeouts at the proxy
- [ ] Structured logs to stdout; error tracking (Sentry); metrics and alerts
- [ ] `/docs` disabled or protected if the API is internal
- [ ] Graceful shutdown (exec-form CMD, lifespan cleanup)
- [ ] Rate limiting on login and expensive endpoints
- [ ] Rollback plan (previous image tag; backwards-compatible migrations)

### Where to deploy

| Option | Notes |
|---|---|
| VM (EC2, DigitalOcean) + Docker/systemd + Nginx | Full control, more ops work |
| Containers as a service (AWS ECS/Fargate, Google Cloud Run, Azure Container Apps) | Run a Docker image, auto-scaling, little ops |
| PaaS (Render, Railway, Fly.io, Heroku) | Easiest; git push to deploy |
| Kubernetes | Large systems, many services; most flexible, most complex |
| Serverless (AWS Lambda via Mangum) | Pay per request; cold starts, connection-pool challenges (use RDS Proxy) |

---

## 11.6 Observability

The three pillars:

| Pillar | Tool examples | Answers |
|---|---|---|
| **Logs** | structlog → stdout → Loki/ELK/CloudWatch | What happened in this request? |
| **Metrics** | Prometheus (`prometheus-fastapi-instrumentator`) + Grafana | How many requests, how slow, how many errors? |
| **Traces** | OpenTelemetry (`opentelemetry-instrumentation-fastapi`) → Jaeger/Tempo/Datadog | Where did the time go across services and DB calls? |

Plus **error tracking** (Sentry has a FastAPI integration).

Key metrics to watch (the "RED" method): **R**ate (requests/sec), **E**rrors (% 5xx), **D**uration (p50/p95/p99 latency). For resources: CPU, memory, DB pool usage, event-loop lag.

---

## 11.7 Performance tuning

### Measure first

- Load test with **Locust**, **k6**, `wrk` or `hey` before and after changes.
- Profile with **py-spy** (sampling profiler, works on running processes) or `pyinstrument`.
- Look at p95/p99 latency, not just averages.

### Common bottlenecks, in order of how often they're the cause

1. **Database**: missing indexes, N+1 queries, fetching too many rows/columns, no pagination, long transactions, pool exhaustion.
2. **Blocking calls in `async def`**: freezes the event loop (chapter 5).
3. **External API calls**: done sequentially instead of concurrently; no timeouts; no connection reuse.
4. **Serialization of huge responses**: paginate; return fewer fields.
5. **CPU-heavy work in requests**: move to workers/queues.
6. **Too few workers/instances** for the CPU available.

### Quick wins

- `uvicorn[standard]` installs **uvloop** and **httptools** (faster event loop and HTTP parser). Included with `fastapi[standard]`.
- Declare a **`response_model` or return type**: recent FastAPI versions serialise these through Pydantic's Rust core, which is faster than the generic encoder.
- Reuse HTTP clients and DB engines (lifespan).
- Cache hot reads in Redis; HTTP caching headers for public data.
- `GZipMiddleware` for large JSON responses (or compress at the proxy).
- Eager loading, indexes, `select` only needed columns.
- Background tasks / queues for slow side effects (email, webhooks).

### Scaling

- **Vertical**: bigger machine, more workers.
- **Horizontal**: more instances behind a load balancer. Requires **statelessness**: no in-memory sessions or caches that must be consistent; use Redis/DB for shared state.
- **Database scaling**: read replicas, connection pooling (PgBouncer), caching, then partitioning/sharding for very large data.
- **Async I/O** improves how many concurrent waiting requests each worker can hold.

---

## Interview questions for this chapter

**Q: How do you run FastAPI in production?**
Uvicorn (via `fastapi run`, `uvicorn --workers`, or Gunicorn with Uvicorn workers), behind a reverse proxy or load balancer that terminates TLS, in Docker. Scale with workers on a VM or replicas in Kubernetes/ECS/Cloud Run. Config from environment variables, migrations as a deploy step, health checks, logging/metrics/tracing.

**Q: Why multiple workers?**
One Uvicorn process runs one event loop on one core; because of the GIL, Python can't use more cores in one process. Multiple worker processes use all cores and add fault isolation.

**Q: Workers in a container or more containers?**
In orchestrated environments, usually one process per container and scale replicas, letting the orchestrator manage health and load balancing. On a single VM, use multiple workers.

**Q: What changes when you run 4 workers instead of 1?**
4 separate processes: separate memory, lifespan, in-process caches, DB pools and WebSocket connections. Shared state (rate limits, caches, sessions, pub/sub) must move to Redis/DB, and total DB connections multiply.

**Q: What does `--proxy-headers` do?**
Makes Uvicorn use `X-Forwarded-For`/`X-Forwarded-Proto` from a trusted proxy, so the app sees the real client IP and the original scheme (https). Restrict it to the proxy's IPs with `--forwarded-allow-ips`.

**Q: When do you need `root_path`?**
When a proxy serves the app under a path prefix (e.g. `/api`) and strips it before forwarding; `root_path` tells FastAPI the prefix so docs and generated URLs are correct.

**Q: How would you find why an endpoint is slow?**
Reproduce and measure (load test, p95 latency), check logs/traces for time spent in DB vs external calls vs Python, enable SQL logging to spot N+1 queries and missing indexes (`EXPLAIN ANALYZE`), profile with py-spy, and check for blocking calls in async code.

**Q: How do you make the app horizontally scalable?**
Keep it stateless: JWT or Redis-backed sessions, Redis caches, shared rate limiting, pub/sub for WebSockets, files in object storage, DB connection pooling; then add instances behind a load balancer.

**Q: How do you deploy database migrations safely?**
Run `alembic upgrade head` once as a separate deploy step (not in every worker's startup), with backwards-compatible migrations so old and new code can run side by side during the rollout.

**Q: What would you monitor for a FastAPI service?**
Request rate, error rate (5xx), latency percentiles per endpoint, CPU/memory, DB pool usage and slow queries, event-loop lag, external API latencies, plus error tracking and alerting on SLOs.
