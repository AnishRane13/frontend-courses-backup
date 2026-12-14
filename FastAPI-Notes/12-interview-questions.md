# 12. Interview Questions and Answers

The final review. Questions are grouped by level and topic. Answer each out loud before reading the answer; if one surprises you, revisit the chapter in brackets.

Answers are written the way you'd say them in an interview: direct first sentence, then the reasoning.

---

## Part A: Fundamentals

**1. What is FastAPI?** *[ch. 1]*
A modern Python web framework for building APIs, based on standard type hints. It's built on Starlette (ASGI web layer) and Pydantic (validation/serialization), and gives you automatic validation, serialization, dependency injection and interactive OpenAPI docs.

**2. Why would you choose FastAPI over Flask?**
Native async support on ASGI, built-in validation and serialization through Pydantic, automatic OpenAPI docs, dependency injection, and editor support from type hints, with better performance for I/O-heavy workloads. Flask is simpler and has a huge ecosystem but needs extensions for most of this.

**3. What is ASGI? How is it different from WSGI?**
ASGI is the async successor to WSGI. WSGI apps are synchronous callables handling one request per worker at a time and can't do WebSockets. ASGI apps are async (`scope, receive, send`), so one process can interleave many connections, and the spec includes WebSockets and lifespan events.

**4. What is Uvicorn?**
An ASGI server. It accepts network connections, parses HTTP (with httptools) and runs the event loop (uvloop), and calls the FastAPI app for each request.

**5. What is Starlette's role?**
It's the web toolkit under FastAPI: routing, Request/Response classes, middleware, WebSockets, background tasks, static files, the test client. `FastAPI` subclasses `Starlette`.

**6. What is Pydantic's role?**
Parsing and validating incoming data into typed objects, serializing outgoing data, and generating JSON Schema for the docs.

**7. Where are the automatic docs?**
Swagger UI at `/docs`, ReDoc at `/redoc`, the schema at `/openapi.json`. They can be renamed or disabled in the `FastAPI()` constructor.

**8. What is a path operation?**
The combination of an HTTP method and a path, e.g. `GET /items/{id}`, registered with a decorator like `@app.get(...)`. The decorated function is the path operation function.

**9. How do path parameters, query parameters and the body differ?**
Path params are part of the URL path and always required. Query params come after `?`, are optional if they have a default. The body carries structured data (JSON), declared with a Pydantic model.

**10. How does FastAPI decide where a parameter comes from?**
Name in the path template → path; Pydantic model → body; simple type → query; explicit `Query`/`Path`/`Body`/`Header`/`Cookie`/`Form`/`File` override this.

**11. What status code does FastAPI return for invalid input?**
422 Unprocessable Content, with a `detail` list giving the location (`loc`), message and type of each error.

**12. How do you set a custom status code?**
`status_code=201` in the decorator for the default, `response.status_code = ...` on an injected `Response` for dynamic codes, or `raise HTTPException(...)` for errors.

**13. How do you return HTML, a file, or a redirect?**
`HTMLResponse` (or `response_class=HTMLResponse`), `FileResponse`, `RedirectResponse`. Returning a Response object directly bypasses `response_model`.

**14. What is `response_model` for?**
Declaring the output schema: it filters fields (e.g. hides passwords), validates the output, converts ORM objects, and documents the response.

**15. Why does the order of route declaration matter?**
Routes match in declaration order, so a fixed path like `/users/me` must be declared before `/users/{user_id}`, or it'll be captured by the parameterised route.

**16. What is `Annotated` used for in FastAPI?**
Attaching metadata (`Query(...)`, `Depends(...)`) to a type without using the default value. It keeps defaults as real Python defaults and allows reusable aliases like `CurrentUser = Annotated[User, Depends(get_current_user)]`.

**17. How do you make a query parameter required?**
Give it no default: `q: str`. Optional: `q: str | None = None`.

**18. How do you accept a list in a query string?**
`tags: Annotated[list[str] | None, Query()] = None` → `?tags=a&tags=b`.

**19. How do you read headers and cookies?**
`Annotated[str | None, Header()]` and `Annotated[str | None, Cookie()]`. Header names are case-insensitive and underscores map to hyphens.

**20. How do you handle file uploads?**
`UploadFile` (spooled to disk, has filename/content_type, async read). Needs `python-multipart`. Validate type and size and generate your own filenames.

---

## Part B: Pydantic and data

**21. What changed in Pydantic v2?**
Rust core (much faster), `model_dump`/`model_validate` naming, `ConfigDict`, `field_validator`/`model_validator`, `from_attributes` instead of `orm_mode`, `X | None` no longer implies a default, settings in a separate package.

**22. What does `from_attributes=True` do?**
Lets Pydantic read data from object attributes (e.g. SQLAlchemy models), including relationships and properties, so ORM objects can be returned through a response model.

**23. How do you implement PATCH?**
A schema with all-optional fields and `model_dump(exclude_unset=True)` to apply only the fields the client sent.

**24. `exclude_unset` vs `exclude_none`?**
`exclude_unset` drops fields not explicitly provided; `exclude_none` drops fields whose value is `None`. Only `exclude_unset` can tell "not sent" from "sent as null".

**25. How do you write a cross-field validation (e.g. passwords match)?**
`@model_validator(mode="after")` that checks both fields and raises `ValueError`.

**26. Why separate schemas for create, update and response?**
They have different fields and rules: create needs a password, update has all-optional fields, response must never include the password but includes server-generated fields. Separate models make each contract explicit and secure, and prevent mass assignment.

**27. How do you return camelCase while using snake_case in Python?**
`alias_generator=to_camel` and `populate_by_name=True` in `model_config`; FastAPI serialises by alias.

**28. How do you manage configuration?**
pydantic-settings `BaseSettings` from env vars/.env, cached with `lru_cache`, injected via `Depends(get_settings)`, secrets as `SecretStr`, overridable in tests.

**29. What does `jsonable_encoder` do?**
Converts models, datetimes, UUIDs, Decimals, etc. into JSON-compatible Python types. FastAPI uses it internally; you use it when building a `JSONResponse` manually or storing data as JSON.

**30. What's a discriminated union?**
A union of models distinguished by a literal field (`Field(discriminator="type")`), so Pydantic picks the right model directly with clear errors.

---

## Part C: Dependency injection

**31. What is dependency injection in FastAPI?**
Declaring needs with `Depends(callable)`; FastAPI resolves the dependency tree per request (parsing their parameters from the request too), caches results within the request, and injects them. Used for DB sessions, auth, permissions, pagination, settings.

**32. What are the benefits?**
Reuse, separation of concerns, automatic docs for dependency parameters, guaranteed cleanup with `yield`, and easy testing through `dependency_overrides`.

**33. What is a `yield` dependency?**
A generator dependency: setup before `yield`, the yielded value is injected, teardown after `yield` (in `finally`) runs when the request is done, even on errors. Classic use: DB session.

**34. Is a dependency called once per request if used several times?**
Yes, results are cached within one request (e.g. the same DB session for the endpoint and `get_current_user`). Use `use_cache=False` to disable.

**35. How do you apply a dependency to all routes in a router?**
`APIRouter(dependencies=[Depends(...)])`, or at include time, or `FastAPI(dependencies=[...])` for the whole app.

**36. How do you create a configurable dependency like `require_role("admin")`?**
A factory function returning an inner dependency, or a class with `__init__` (config) and `__call__` (the check).

**37. How do you override a dependency in tests?**
`app.dependency_overrides[original_func] = fake_func`, then `.clear()` after the test.

**38. Can you use a `yield` dependency's resource in a background task?**
You shouldn't: teardown (e.g. closing the session) may run before the task does. Create a new resource inside the task.

**39. What happens if a `yield` dependency catches an exception and doesn't re-raise?**
The exception is swallowed and FastAPI can't produce the right response; modern FastAPI raises an error for this. Always re-raise after cleanup.

**40. Can a class be a dependency?**
Yes: `Depends(MyClass)` or `Annotated[MyClass, Depends()]` calls the constructor, whose parameters are resolved from the request.

---

## Part D: Async and performance

**41. When do you use `async def` vs `def`?**
`async def` when all I/O inside is awaitable (async DB driver, httpx.AsyncClient). `def` for blocking libraries; FastAPI runs those in a thread pool. Never block inside `async def`.

**42. What happens with `time.sleep` or `requests.get` inside `async def`?**
They block the event loop, freezing all other requests on that worker until they finish.

**43. How does FastAPI run sync endpoints?**
In a thread pool via AnyIO (default limit 40 threads per process).

**44. Is async always faster?**
No. It increases concurrency for I/O-bound work. It doesn't make CPU work faster, and misused it's slower than sync.

**45. How do you call a blocking function from async code?**
`await run_in_threadpool(fn, ...)` or `await asyncio.to_thread(fn, ...)`.

**46. How do you make several external calls concurrently?**
`asyncio.gather` or `TaskGroup` with a shared `httpx.AsyncClient` and timeouts.

**47. How do you handle CPU-heavy tasks?**
Offload to a task queue (Celery/ARQ) or a process pool; return 202 with a job ID if it's long. Threads don't help because of the GIL.

**48. What is the GIL?**
CPython's lock allowing one thread to execute Python bytecode at a time. I/O releases it; CPU-bound parallelism needs multiple processes.

**49. Why reuse HTTP clients and DB engines?**
They hold connection pools; creating them per request means new TCP/TLS handshakes and connection churn. Create once in the lifespan, close on shutdown.

**50. How would you find a performance problem?**
Measure (load tests, p95/p99 latency, traces), check DB queries (N+1, missing indexes via EXPLAIN), external call latencies, blocking calls in async code, and profile with py-spy.

---

## Part E: Databases

**51. How do you connect FastAPI to a database?**
SQLAlchemy engine created once (pool), a sessionmaker, and a `get_db` yield dependency providing one session per request. Models with SQLAlchemy, schemas with Pydantic, migrations with Alembic.

**52. Why one session per request?**
Sessions aren't thread-safe and represent a unit of work/transaction; sharing across requests mixes transactions and causes concurrency bugs.

**53. What is the N+1 problem?**
One query for N rows plus one lazy-load query per row for a relationship. Fix with `selectinload`/`joinedload`.

**54. `selectinload` vs `joinedload`?**
`selectinload` = extra `IN` query, best for collections. `joinedload` = JOIN, best for many-to-one.

**55. Why Alembic?**
Versioned, reviewable, reversible schema migrations. `create_all` only creates missing tables.

**56. What can Alembic autogenerate miss?**
Renames (seen as drop + add), some type/constraint/server-default changes. Always review generated migrations.

**57. Sync or async SQLAlchemy?**
Sync is simpler and fine for most apps (run in threads). Async scales better for high concurrency but requires eager loading, `expire_on_commit=False`, awaiting every DB call, and async drivers.

**58. What is `MissingGreenlet`?**
An async SQLAlchemy error from implicit I/O, usually lazy-loading a relationship. Fix with eager loading or awaitable attributes.

**59. How do you prevent duplicate usernames reliably?**
A unique constraint in the DB, catching `IntegrityError` → 409. Pre-checks alone can race.

**60. Offset vs cursor pagination?**
Offset is simple with random access but slow on deep pages and unstable under inserts. Cursor/keyset uses an indexed value, is fast and stable, but no page jumping.

**61. How do you do a multi-step operation atomically?**
One transaction (`with session.begin():`), rolling back on error; row locks (`with_for_update`) for concurrent updates to the same rows.

**62. How many DB connections does your app use?**
Instances × workers × (pool_size + max_overflow). Keep it under the DB limit; use PgBouncer if needed.

**63. What's SQLModel?**
A library combining SQLAlchemy and Pydantic so one class can be a table and a schema. Less duplication for simple CRUD; plain SQLAlchemy offers more control for complex apps.

---

## Part F: Security

**64. How do you store passwords?**
Argon2 or bcrypt hashes (salted, slow), via pwdlib. Never plain text, encryption or fast hashes.

**65. Explain the JWT login flow.**
Client posts credentials (form) to `/token`; server verifies and returns a signed JWT with `sub` and `exp`. Client sends `Authorization: Bearer <jwt>`. A `get_current_user` dependency (with `OAuth2PasswordBearer`) decodes and verifies it, loads the user, raises 401 otherwise.

**66. What's inside a JWT? Is it encrypted?**
Header, payload (claims like sub, exp, iat), signature. Encoded, not encrypted: anyone can read the payload, but can't modify it without breaking the signature.

**67. How do you log out with JWTs?**
Short-lived access tokens; revoke the server-stored refresh token and clear its cookie; deny-list `jti`s in Redis for immediate revocation.

**68. Access vs refresh tokens?**
Access: short-lived, sent with every request. Refresh: long-lived, stored securely (HttpOnly cookie + server-side record), used only to get new access tokens, rotated on use.

**69. Where should a SPA keep tokens?**
Access token in memory, refresh token in an HttpOnly, Secure, SameSite cookie. Not in localStorage (XSS).

**70. 401 vs 403?**
401: not authenticated. 403: authenticated but not allowed.

**71. How do you implement role-based access?**
A dependency wrapping `get_current_user` that checks `user.role` and raises 403, used per route or per router. Plus ownership checks for user-owned resources.

**72. What is IDOR / broken object level authorization?**
Accessing another user's resource by changing an ID because the endpoint doesn't check ownership. Always verify the current user may access the specific object.

**73. What's mass assignment and how does FastAPI help prevent it?**
Clients setting fields they shouldn't (`is_admin`). Input Pydantic models only include allowed fields; with `extra="forbid"` unknown fields are rejected.

**74. What is CORS? Configure it.**
Browser rule controlling cross-origin reads. `CORSMiddleware` with exact `allow_origins`, `allow_credentials=True` if using cookies/auth headers (incompatible with `*`), methods and headers. Preflight OPTIONS is handled automatically.

**75. What is CSRF and when does it apply?**
Forged requests from another site using the victim's cookies. Applies to cookie-based auth; mitigate with SameSite cookies, CSRF tokens, Origin checks. Bearer header auth isn't vulnerable.

**76. HS256 vs RS256?**
Shared secret vs private/public key pair. RS256 lets other services verify tokens without being able to sign them.

**77. Why `secrets.compare_digest`?**
Constant-time comparison prevents timing attacks on secrets like API keys.

**78. How do you protect a login endpoint from brute force?**
Rate limiting (per IP and per account, Redis-backed), slow password hashing, generic error messages, optional lockout/CAPTCHA after failures, and monitoring.

**79. How do you add "Login with Google"?**
OAuth2 authorization code flow with PKCE via a library like Authlib or a managed provider; then issue your own session/JWT or verify the provider's tokens using its JWKS public keys.

**80. What security headers would you add?**
`Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options`/CSP `frame-ancestors`, `Referrer-Policy`, and a Content-Security-Policy for HTML pages. Usually set at the proxy or via middleware.

---

## Part G: Errors, middleware, lifespan

**81. How do you raise a 404?**
`raise HTTPException(status_code=404, detail="Not found")`.

**82. How do you customise error responses globally?**
`@app.exception_handler(SomeException)` returning a `JSONResponse`; override `RequestValidationError` for 422 format and Starlette's `HTTPException` for HTTP errors.

**83. Why handle Starlette's `HTTPException` instead of FastAPI's?**
Starlette raises its own for unmatched routes (404) and methods (405); FastAPI's is a subclass, so one handler covers both.

**84. What is middleware? Give examples.**
Code wrapping every request/response: request IDs, timing, logging, CORS, GZip, trusted hosts, HTTPS redirect, security headers.

**85. Middleware vs dependencies?**
Middleware for global cross-cutting concerns on raw requests; dependencies for per-route logic with parsed data that should appear in docs (auth, DB, permissions).

**86. Middleware execution order?**
Last added = outermost: runs first on the request, last on the response.

**87. What's the lifespan?**
An async context manager passed to `FastAPI(lifespan=...)`: code before `yield` runs at startup, after `yield` at shutdown. Replaces deprecated `on_event`.

**88. What would you put in the lifespan?**
Creating/closing DB engines, HTTP clients, Redis connections, loading ML models, warming caches.

---

## Part H: Architecture and advanced topics

**89. How do you structure a large FastAPI project?**
Routers per domain, schemas, models, services for business logic, shared dependencies, core (config/security/database), Alembic migrations, tests. Feature-based folders for large codebases. Thin routers.

**90. `BackgroundTasks` vs Celery?**
BackgroundTasks: in-process, after the response, not durable. Celery: separate workers with a broker, retries, scheduling, monitoring. Important or long work → Celery.

**91. How do WebSockets work in FastAPI, and how do you scale them?**
`@app.websocket` with `accept`, `receive_*`, `send_*`, handling `WebSocketDisconnect`. Scale with Redis Pub/Sub (or similar) so messages reach clients connected to other processes; load balancer must support upgrades.

**92. SSE vs WebSockets?**
SSE: one-way server → client over HTTP, auto-reconnect, great for notifications and streaming LLM output. WebSockets: bidirectional.

**93. How do you stream a large response?**
`StreamingResponse` with a (async) generator, e.g. CSV exports or LLM tokens, so memory stays low and the client receives data immediately.

**94. How do you version an API?**
URL prefixes via routers (`/api/v1`); new major version only for breaking changes; deprecate old versions with notice.

**95. How do you add caching?**
HTTP caching headers/ETags for public data; Redis cache-aside with TTLs and invalidation on writes; avoid stampedes; never share private data under common keys.

**96. How do you implement rate limiting?**
At the edge or with slowapi + Redis; return 429 with Retry-After; key by user or IP (trusted proxy headers).

**97. How would you design idempotent POST endpoints (e.g. payments)?**
Accept an `Idempotency-Key` header, store the key with the result (Redis/DB with a unique constraint), and return the stored result for repeated keys instead of performing the action again.

**98. How do you generate a typed frontend client?**
From `/openapi.json` using openapi-typescript/orval/openapi-generator, with clean `operation_id`s, so API changes surface as TypeScript compile errors.

**99. How do you serve a React app and a FastAPI API together?**
Either separate origins with CORS configured, or same origin behind a proxy (Nginx routes `/api` to FastAPI and `/` to the static build), which avoids CORS and simplifies cookie auth. In development, the Vite/Next dev proxy.

**100. How do you handle long-running jobs triggered by the user (e.g. video processing)?**
Enqueue a job (Celery/ARQ), return 202 with a job ID, store status in DB/Redis, let the client poll `GET /jobs/{id}` or push updates via WebSocket/SSE.

---

## Part I: Testing and deployment

**101. How do you test FastAPI apps?**
pytest + `TestClient`, fixtures for a test DB and users, dependency overrides, mocks for external services, parametrized validation tests, CI.

**102. How do you isolate tests from each other?**
Per-test transactions rolled back (or recreated tables), cleared dependency overrides, no shared mutable state.

**103. Does TestClient run the lifespan?**
Only as a context manager: `with TestClient(app) as client:`.

**104. How do you test async code directly?**
`httpx.AsyncClient(transport=ASGITransport(app=app))` in an `@pytest.mark.anyio` test.

**105. How do you deploy FastAPI?**
Docker image running Uvicorn (`fastapi run`), behind a reverse proxy/load balancer with TLS, config from env vars, migrations as a deploy step, health checks, logs/metrics/traces, scaled with workers or replicas.

**106. Why not `--reload` in production?**
It watches the filesystem and restarts processes: wasteful and unstable. It's a development tool.

**107. What are proxy headers and root_path?**
`--proxy-headers` trusts X-Forwarded-* from the proxy for real client IP and scheme. `root_path` tells the app it's served under a path prefix so docs/URLs are correct.

**108. How do you make the service horizontally scalable?**
Stateless processes: shared state in Redis/DB, files in object storage, JWT or shared sessions, pub/sub for WebSockets, pooled DB connections.

---

## Part J: Scenario questions (senior-leaning)

**109. "Our API is slow under load, but each request is fast when tested alone." What do you check?**
Blocking code in `async def` endpoints (event loop stalls), thread pool exhaustion (40 threads) for sync endpoints doing slow I/O, DB connection pool exhaustion (requests waiting for a connection), too few workers for CPU, and external calls without timeouts. Confirm with metrics: event-loop lag, pool wait times, p99 latency per endpoint, py-spy.

**110. "Users sometimes see other users' data." Where do you look?**
Missing ownership checks (IDOR), caching keyed without the user ID, module-level mutable state shared across requests (e.g. a global variable holding the "current user"), reused DB sessions across requests, or CDN caching of authenticated responses (missing `Cache-Control: private`).

**111. "The frontend shows a CORS error on one endpoint only."**
Likely that endpoint returns a 500 (error responses without CORS headers look like CORS errors) or is a non-simple request whose preflight fails (method/header not allowed). Check server logs first, then the CORS config and middleware order.

**112. "We need to send an email after signup, but it slows the response."**
`BackgroundTasks` if losing an occasional email is acceptable; otherwise enqueue a job in Celery/ARQ with retries. Never block the response on SMTP.

**113. "Design the backend for a blog with users, posts, comments and likes."**
Models: User, Post (FK user), Comment (FK post, FK user), Like (unique (user, post)). Routers per domain, JWT auth with refresh cookies, ownership checks for edit/delete, cursor pagination for feeds, eager loading for authors, counts via aggregate queries or denormalised counters, Redis cache for popular posts, Alembic migrations, background tasks/queue for notifications, tests for authz and validation, Docker + Postgres deployment.

**114. "How do you migrate a column from `name` to `first_name`/`last_name` without downtime?"**
Add new nullable columns; deploy code that writes both old and new; backfill existing rows; switch reads to new columns; stop writing the old one; drop it in a later migration. Each step backwards compatible.

**115. "An external API you depend on is flaky."**
Timeouts on every call, retries with exponential backoff and jitter for idempotent requests, a circuit breaker to fail fast when it's down, caching of last good responses where acceptable, and moving non-urgent calls to background jobs. Monitor its latency and error rate separately.

---

## Last-minute summary

- FastAPI = **Starlette** (web) + **Pydantic** (data) + DI + OpenAPI, on **ASGI** (Uvicorn).
- **Type hints** drive parsing, validation, docs and editor support.
- **`response_model`** filters and documents output; separate input/output schemas.
- **`Depends`** for everything reusable; `yield` for setup/teardown; overrides for tests.
- **`async def` only with awaitable I/O**; blocking code goes in `def` or a thread pool.
- **SQLAlchemy 2.0** + **Alembic**; one session per request; eager-load to avoid N+1.
- **Argon2/bcrypt** for passwords, **JWT** with short expiry + refresh tokens, **ownership checks**, strict **CORS**.
- **Exception handlers**, **middleware**, **lifespan** for cross-cutting concerns.
- **TestClient** + fixtures + overrides; **Docker** + proxy + workers/replicas; logs, metrics, traces.
