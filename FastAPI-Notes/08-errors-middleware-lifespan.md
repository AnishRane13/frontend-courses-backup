# 8. Errors, Middleware and Lifespan

This chapter covers what happens *around* your endpoints: turning errors into good responses, code that runs on every request (middleware), and code that runs once at startup and shutdown (lifespan).

---

## 8.1 `HTTPException`

```python
from fastapi import HTTPException, status

@app.get("/posts/{post_id}")
def get_post(post_id: int, db: SessionDep):
    post = db.get(Post, post_id)
    if post is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Post not found",              # str, dict or list: anything JSON-serialisable
            headers={"X-Error-Code": "POST_404"}, # optional
        )
    return post
```

Response: `404` with body `{"detail": "Post not found"}`.

- **`raise`, don't `return`** it. Raising stops execution immediately, even from deep inside a dependency or helper function, which is why auth dependencies can reject a request from anywhere.
- `detail` can be structured: `detail={"code": "POST_NOT_FOUND", "message": "..."}`.

### FastAPI's vs Starlette's `HTTPException`

FastAPI's `HTTPException` subclasses Starlette's, adding support for `headers` and any JSON `detail`. Starlette itself raises *its* `HTTPException` for 404 (no route matched) and 405 (wrong method). So a handler registered for **Starlette's** class catches both yours and Starlette's:

```python
from starlette.exceptions import HTTPException as StarletteHTTPException
```

---

## 8.2 Validation errors (422)

When request data fails validation, FastAPI raises `RequestValidationError`, and the default handler returns:

```json
{
  "detail": [
    {
      "type": "missing",
      "loc": ["body", "title"],
      "msg": "Field required",
      "input": {"content": "hi"}
    }
  ]
}
```

`loc` tells you exactly where: `["body", "title"]`, `["query", "page"]`, `["path", "post_id"]`. Frontends can map these to form fields.

Note: validation of **your response** against `response_model` failing raises `ResponseValidationError`, which results in a **500**: that's a bug in your code, not the client's fault.

---

## 8.3 Custom exception handlers

### Handling your own domain exceptions

A clean pattern: raise **domain exceptions** in your service layer (which shouldn't know about HTTP), and translate them to HTTP in one place.

```python
class AppError(Exception):
    status_code = 400
    code = "APP_ERROR"

    def __init__(self, message: str):
        self.message = message

class NotFoundError(AppError):
    status_code = 404
    code = "NOT_FOUND"

class PermissionDeniedError(AppError):
    status_code = 403
    code = "FORBIDDEN"

@app.exception_handler(AppError)
async def app_error_handler(request: Request, exc: AppError):
    return JSONResponse(
        status_code=exc.status_code,
        content={"error": {"code": exc.code, "message": exc.message}},
    )

# Service code
def get_post(db, post_id):
    post = db.get(Post, post_id)
    if not post:
        raise NotFoundError(f"Post {post_id} not found")
    return post
```

Handlers match by class **including subclasses**, so one handler for `AppError` covers all of them.

### Overriding the default handlers

```python
from fastapi.exceptions import RequestValidationError
from fastapi.exception_handlers import (
    http_exception_handler as default_http_handler,
    request_validation_exception_handler as default_validation_handler,
)

@app.exception_handler(RequestValidationError)
async def validation_handler(request: Request, exc: RequestValidationError):
    # Simplify errors for the frontend: {"errors": {"title": "Field required"}}
    errors = {".".join(map(str, e["loc"][1:])): e["msg"] for e in exc.errors()}
    return JSONResponse(status_code=422, content={"errors": errors})

@app.exception_handler(StarletteHTTPException)
async def http_handler(request: Request, exc: StarletteHTTPException):
    logger.info("HTTP %s on %s: %s", exc.status_code, request.url.path, exc.detail)
    return await default_http_handler(request, exc)    # reuse FastAPI's default formatting
```

### Catch-all for unexpected errors

```python
@app.exception_handler(Exception)
async def unhandled(request: Request, exc: Exception):
    logger.exception("Unhandled error on %s %s", request.method, request.url.path)
    return JSONResponse(status_code=500, content={"error": {"code": "INTERNAL", "message": "Something went wrong"}})
```

Never send tracebacks or exception messages to clients in production: they leak internals. Log them (with a request ID), and report to an error tracker like Sentry.

### HTML vs JSON errors in one app

A common requirement when an app serves both pages and an API:

```python
@app.exception_handler(StarletteHTTPException)
async def http_handler(request: Request, exc: StarletteHTTPException):
    if request.url.path.startswith("/api"):
        return JSONResponse({"detail": exc.detail}, status_code=exc.status_code, headers=exc.headers)
    return templates.TemplateResponse(
        request, "error.html", {"status_code": exc.status_code, "title": exc.detail},
        status_code=exc.status_code,
    )
```

### A consistent error format

Pick one format and use it everywhere. Many teams follow **RFC 9457 "Problem Details"** (`application/problem+json`):

```json
{"type": "https://api.example.com/errors/not-found", "title": "Not Found", "status": 404, "detail": "Post 42 not found", "instance": "/posts/42"}
```

---

## 8.4 Middleware

Middleware wraps **every request and response**. It runs before routing and after the endpoint.

```
Request  → [Middleware A] → [Middleware B] → Endpoint
Response ← [Middleware A] ← [Middleware B] ←
```

### Function middleware

```python
import time, uuid, logging

logger = logging.getLogger("app")

@app.middleware("http")
async def add_request_context(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID", uuid.uuid4().hex)
    request.state.request_id = request_id
    start = time.perf_counter()

    response = await call_next(request)            # run the rest of the app

    duration_ms = (time.perf_counter() - start) * 1000
    response.headers["X-Request-ID"] = request_id
    response.headers["X-Process-Time-Ms"] = f"{duration_ms:.1f}"
    logger.info("%s %s %s %.1fms", request.method, request.url.path, response.status_code, duration_ms)
    return response
```

### Order

Middleware added **later** wraps the earlier ones, so it runs **first** on the request:

```python
app.add_middleware(A)
app.add_middleware(B)
# Request:  B → A → app
# Response: app → A → B
```

Rule of thumb: add CORS **last** so it's outermost and also decorates error responses (otherwise a 500 can show up in the browser as a confusing "CORS error").

### Built-in middleware

```python
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware

app.add_middleware(GZipMiddleware, minimum_size=1000)            # compress responses > 1 KB
app.add_middleware(TrustedHostMiddleware, allowed_hosts=["example.com", "*.example.com"])
app.add_middleware(HTTPSRedirectMiddleware)                      # http → https
app.add_middleware(CORSMiddleware, allow_origins=[...], allow_credentials=True, allow_methods=["*"], allow_headers=["*"])
```

Others from the ecosystem: Starlette `SessionMiddleware` (signed cookie sessions), Sentry, OpenTelemetry, Prometheus instrumentation.

### Middleware vs dependencies

| | Middleware | Dependency |
|---|---|---|
| Runs for | **Every** request (including 404s, static files, docs) | Only routes that declare it |
| Sees | Raw request and final response | Parsed, validated parameters |
| In OpenAPI docs | No | Yes |
| Can access route info / path params | Not easily | Yes |
| Good for | Logging, timing, request IDs, CORS, compression, security headers | Auth, DB sessions, permissions, pagination |

**Interview point:** auth usually belongs in **dependencies**, not middleware: it needs per-route rules, appears in the docs, and is easy to override in tests.

### Performance note

`@app.middleware("http")` (Starlette's `BaseHTTPMiddleware`) has some overhead and quirks with streaming responses and background tasks. For high-performance or streaming-heavy apps, write **pure ASGI middleware**:

```python
class RequestIdMiddleware:
    def __init__(self, app):
        self.app = app

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            return await self.app(scope, receive, send)

        request_id = uuid.uuid4().hex.encode()

        async def send_with_header(message):
            if message["type"] == "http.response.start":
                message.setdefault("headers", []).append((b"x-request-id", request_id))
            await send(message)

        await self.app(scope, receive, send_with_header)

app.add_middleware(RequestIdMiddleware)
```

---

## 8.5 Lifespan: startup and shutdown

Code that runs **once** when the app starts and once when it stops: opening DB pools, creating HTTP clients, loading ML models, warming caches, closing everything cleanly.

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # ---- startup ----
    app.state.http = httpx.AsyncClient(timeout=10)
    app.state.redis = redis.asyncio.from_url(settings.redis_url)
    app.state.model = load_ml_model("model.pkl")          # slow; do it once
    logger.info("Startup complete")

    yield                                                 # app handles requests here

    # ---- shutdown ----
    await app.state.http.aclose()
    await app.state.redis.aclose()
    await engine.dispose()
    logger.info("Shutdown complete")

app = FastAPI(lifespan=lifespan)
```

Using the resources:

```python
@app.post("/predict")
async def predict(data: Features, request: Request):
    return {"result": request.app.state.model.predict([data.values])}
```

Or yield a dict as **lifespan state**, available as `request.state`:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    async with httpx.AsyncClient() as client:
        yield {"http": client}

@app.get("/x")
async def x(request: Request):
    client = request.state.http
```

Notes:
- `@app.on_event("startup")` / `("shutdown")` is the **old, deprecated** way. Use `lifespan`. (They can't be combined: if you pass `lifespan`, `on_event` handlers don't run.)
- If startup raises, the app doesn't start: good, fail fast.
- Each **worker process** runs its own lifespan. With 4 workers, the ML model loads 4 times (4× memory).
- Lifespan doesn't run for mounted sub-applications.
- In tests, `TestClient` runs the lifespan only when used as a context manager: `with TestClient(app) as client:`.

---

## 8.6 Logging

```python
import logging, sys

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
    stream=sys.stdout,                    # containers: log to stdout, let the platform collect
)
logger = logging.getLogger(__name__)
```

Production practices:
- **Structured (JSON) logs** (e.g. `structlog`, `python-json-logger`) so tools can search fields like `request_id`, `user_id`, `status`.
- Include a **request ID** in every log line (set in middleware, stored with `contextvars`), and return it in a response header so support can find a user's failing request.
- Log at the right level: `INFO` for normal events, `WARNING` for handled problems, `ERROR`/`exception` for failures (with traceback).
- Never log secrets, tokens, passwords or full personal data.

---

## Interview questions for this chapter

**Q: How do you return a 404 in FastAPI?**
`raise HTTPException(status_code=404, detail="...")`. Raising (not returning) stops execution immediately, even from a dependency or helper.

**Q: How do you customise the 422 validation error format?**
Register a handler: `@app.exception_handler(RequestValidationError)`, read `exc.errors()`, return a `JSONResponse` in your format.

**Q: Why register handlers for Starlette's `HTTPException` rather than FastAPI's?**
Starlette raises its own `HTTPException` for unmatched routes (404) and wrong methods (405). FastAPI's subclasses it, so handling Starlette's class covers both.

**Q: What happens when your return value doesn't match `response_model`?**
FastAPI raises `ResponseValidationError` → 500. It's treated as a server bug.

**Q: How should an app handle unexpected exceptions?**
A catch-all handler (or the default 500) that logs the full traceback with a request ID and reports to error tracking, while returning a generic message without internal details.

**Q: Middleware vs dependency: when do you use each?**
Middleware for cross-cutting concerns on every request (logging, timing, request IDs, CORS, compression, security headers). Dependencies for per-route logic needing parsed data and documentation: auth, DB sessions, permissions.

**Q: In what order does middleware run?**
The last added is the outermost: it runs first on the request and last on the response.

**Q: How do you run code at startup and shutdown?**
A `lifespan` async context manager passed to `FastAPI(lifespan=...)`: setup before `yield`, cleanup after. Store shared resources on `app.state` or yield a state dict. `on_event` is deprecated.

**Q: You load an ML model at startup and run 4 workers. What happens to memory?**
Each worker is a separate process with its own lifespan, so the model is loaded 4 times. Options: fewer workers with async/threads, a separate model-serving service, or preloading before forking (copy-on-write) where the server supports it.

**Q: Why might a 500 error appear as a CORS error in the browser?**
If the error response doesn't carry CORS headers (because CORS middleware didn't wrap it), the browser blocks it and reports CORS. Make CORS the outermost middleware and check the server logs for the real error.
