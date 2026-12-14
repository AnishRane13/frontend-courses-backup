# 9. Project Structure and Advanced Features

A single `main.py` is fine for learning. Real projects split code into modules, and use features like background tasks, WebSockets, streaming, caching and rate limiting.

---

## 9.1 `APIRouter`

`APIRouter` is a mini-app: group related routes in their own file, then include them in the main app.

```python
# app/routers/posts.py
from fastapi import APIRouter

router = APIRouter(
    prefix="/posts",
    tags=["posts"],                                    # grouping in /docs
    responses={404: {"description": "Not found"}},     # documented for every route
)

@router.get("", response_model=list[PostOut])          # → GET /posts
def list_posts(db: SessionDep): ...

@router.get("/{post_id}", response_model=PostOut)      # → GET /posts/{post_id}
def get_post(post: PostDep): ...
```

```python
# app/main.py
from app.routers import posts, users, auth

app = FastAPI()
app.include_router(auth.router)
app.include_router(users.router)
app.include_router(posts.router)

# Versioning / prefixes / shared dependencies at include time
app.include_router(admin.router, prefix="/admin", dependencies=[Depends(require_admin)])
```

Routers can include other routers, so you can build `/api/v1` from many smaller routers:

```python
api_v1 = APIRouter(prefix="/api/v1")
api_v1.include_router(posts.router)
api_v1.include_router(users.router)
app.include_router(api_v1)
```

---

## 9.2 Recommended project layout

Two common styles. **By layer** (fine for small/medium apps):

```
app/
├── main.py              # create app, middleware, include routers, lifespan
├── config.py            # Settings (pydantic-settings)
├── database.py          # engine, SessionLocal, Base, get_db
├── dependencies.py      # shared deps: get_current_user, pagination…
├── models/              # SQLAlchemy models
│   ├── user.py
│   └── post.py
├── schemas/             # Pydantic schemas
│   ├── user.py
│   └── post.py
├── routers/             # HTTP layer: thin, calls services
│   ├── auth.py
│   ├── users.py
│   └── posts.py
├── services/            # business logic, no HTTP concepts
│   └── post_service.py
└── core/
    ├── security.py      # hashing, JWT
    └── exceptions.py
tests/
migrations/              # Alembic
pyproject.toml
Dockerfile
.env.example
```

**By feature / domain** (scales better for large apps; each domain owns everything about itself):

```
app/
├── main.py
├── core/ (config, database, security)
├── auth/   (router.py, schemas.py, service.py, dependencies.py)
├── users/  (router.py, models.py, schemas.py, service.py)
└── posts/  (router.py, models.py, schemas.py, service.py, dependencies.py)
```

### Layering: keep routers thin

```python
# routers/posts.py: HTTP concerns only
@router.post("", response_model=PostOut, status_code=201)
def create_post(data: PostCreate, db: SessionDep, user: CurrentUser):
    return post_service.create_post(db, author=user, data=data)

# services/post_service.py: business rules, reusable from CLI scripts, workers, tests
def create_post(db: Session, author: User, data: PostCreate) -> Post:
    if author.is_banned:
        raise PermissionDeniedError("Banned users can't post")
    post = Post(**data.model_dump(), user_id=author.id)
    db.add(post)
    db.commit()
    db.refresh(post)
    return post
```

Some teams add a **repository** layer (all SQL in one place) under the services. It's worth it when queries are complex or you want to swap storage; for simple CRUD it can be over-engineering. Being able to argue both sides is what interviewers want.

### Avoiding circular imports

- `database.py` defines `Base`; models import `Base`; nothing in `database.py` imports models.
- Use string references in relationships: `relationship("Post")`.
- With `from __future__ import annotations` or `TYPE_CHECKING` blocks for type-only imports.

---

## 9.3 Background tasks

Run something **after the response is sent**, in the same process:

```python
from fastapi import BackgroundTasks

def send_welcome_email(email: str, username: str):
    ...                                   # slow SMTP call

@app.post("/users", status_code=201)
def register(data: UserCreate, background_tasks: BackgroundTasks, db: SessionDep):
    user = create_user(db, data)
    background_tasks.add_task(send_welcome_email, user.email, user.username)
    return user                           # client gets the response immediately
```

- Tasks can be `def` (run in the thread pool) or `async def`.
- Can be added from dependencies too (inject `BackgroundTasks` there).
- Don't reuse the request's DB session inside the task: open a new one.

### Limitations: when to use a real task queue instead

| `BackgroundTasks` | Celery / ARQ / RQ / Dramatiq |
|---|---|
| Same process as the API | Separate worker processes/machines |
| Lost if the server restarts or crashes | Persisted in a broker (Redis/RabbitMQ) |
| No retries, no scheduling, no monitoring | Retries, schedules (cron), result storage, dashboards (Flower) |
| Uses the API's CPU and memory | Scales independently |
| Good for: small, quick, losable work (sending a notification, logging, cache warm-up) | Good for: emails that must be sent, payments, video/report processing, anything long or important |

---

## 9.4 WebSockets

Two-way, long-lived connections, for chat, live notifications, collaborative editing, live dashboards.

```python
from fastapi import WebSocket, WebSocketDisconnect

class ConnectionManager:
    def __init__(self):
        self.active: list[WebSocket] = []

    async def connect(self, ws: WebSocket):
        await ws.accept()
        self.active.append(ws)

    def disconnect(self, ws: WebSocket):
        self.active.remove(ws)

    async def broadcast(self, message: str):
        for ws in self.active:
            await ws.send_text(message)

manager = ConnectionManager()

@app.websocket("/ws/chat/{room}")
async def chat(ws: WebSocket, room: str, token: str | None = None):
    user = verify_ws_token(token)              # browsers can't set headers on WebSocket: use query/cookie
    if not user:
        await ws.close(code=1008)              # policy violation
        return
    await manager.connect(ws)
    try:
        while True:
            text = await ws.receive_text()     # or receive_json()
            await manager.broadcast(f"{user.username}: {text}")
    except WebSocketDisconnect:
        manager.disconnect(ws)
```

**Scaling caveat (common interview question):** the `ConnectionManager` above lives in **one process's memory**. With multiple workers or servers, users connected to different processes can't see each other's messages. Fix: a **pub/sub** backend: each process subscribes to Redis Pub/Sub (or NATS/Kafka) and forwards messages to its local connections. Load balancers also need WebSocket support (and often sticky sessions).

### WebSockets vs SSE vs polling

| | Polling | Server-Sent Events (SSE) | WebSockets |
|---|---|---|---|
| Direction | Client asks repeatedly | Server → client only | Both ways |
| Protocol | Plain HTTP | Plain HTTP (`text/event-stream`) | Upgraded connection |
| Reconnect | N/A | Automatic in browsers | Manual |
| Good for | Rare updates, simplicity | Notifications, progress, **LLM token streaming** | Chat, games, collaboration |

SSE in FastAPI is a `StreamingResponse` with `media_type="text/event-stream"` (see chapter 2).

---

## 9.5 Static files and templates

```python
from fastapi.staticfiles import StaticFiles
from fastapi.templating import Jinja2Templates

BASE_DIR = Path(__file__).resolve().parent
app.mount("/static", StaticFiles(directory=BASE_DIR / "static"), name="static")
templates = Jinja2Templates(directory=BASE_DIR / "templates")

@app.get("/", include_in_schema=False)
def home(request: Request, db: SessionDep):
    posts = db.scalars(select(Post)).all()
    return templates.TemplateResponse(request, "home.html", {"posts": posts})
```

In templates: `{{ url_for('static', path='css/style.css') }}` and `{{ url_for('post_page', post_id=post.id) }}` (route names are the function names).

- Build paths from `__file__`, not relative strings, so the app works from any working directory.
- In production, let **Nginx/CDN** serve static files; Python serving them works but is slower.
- `app.mount()` attaches a whole separate ASGI app at a path (static files, another FastAPI app, a Flask app via `WSGIMiddleware`). Mounted apps have their own docs and middleware.

---

## 9.6 OpenAPI customisation

```python
app = FastAPI(
    title="Blog API",
    version="1.2.0",
    description="API for the blog. **Markdown** supported.",
    contact={"name": "Team", "email": "team@example.com"},
    openapi_tags=[
        {"name": "posts", "description": "Create and read posts"},
        {"name": "auth", "description": "Login and tokens"},
    ],
    docs_url="/docs",                    # None to disable
    redoc_url=None,
    openapi_url="/openapi.json",
    root_path="/api",                    # when served behind a proxy under /api
    servers=[{"url": "https://api.example.com"}],
)
```

- `include_in_schema=False` hides a route (HTML pages, health checks).
- `operation_id` and `generate_unique_id_function` give generated clients clean method names.
- **Client generation**: tools like `openapi-typescript`, `orval` or `openapi-generator` turn `/openapi.json` into a typed TypeScript client for your frontend. Backend changes then show up as compile errors in the frontend, a big full-stack win to mention in interviews.

---

## 9.7 API versioning

| Strategy | Example | Notes |
|---|---|---|
| **URL path** | `/api/v1/posts`, `/api/v2/posts` | Most common, explicit, easy with routers |
| Header | `Accept: application/vnd.blog.v2+json` | Cleaner URLs, harder to test in browser |
| Query param | `/posts?version=2` | Rare |

With routers: `app.include_router(v1_router, prefix="/api/v1")`, `app.include_router(v2_router, prefix="/api/v2")`. Only bump the major version for **breaking** changes; adding fields or endpoints is non-breaking.

---

## 9.8 Caching

### HTTP caching (free performance)

```python
@app.get("/posts/{post_id}")
def get_post(post: PostDep, request: Request, response: Response):
    etag = f'"{post.id}-{post.updated_at.timestamp()}"'
    if request.headers.get("if-none-match") == etag:
        return Response(status_code=304)                     # not modified: no body
    response.headers["ETag"] = etag
    response.headers["Cache-Control"] = "public, max-age=60"
    return post
```

### Application caching with Redis

```python
import json
import redis.asyncio as redis

r = redis.from_url("redis://localhost:6379", decode_responses=True)

async def get_popular_posts(db) -> list[dict]:
    cached = await r.get("popular_posts")
    if cached:
        return json.loads(cached)                     # cache hit
    posts = await load_popular_posts(db)              # cache miss → DB
    data = [PostOut.model_validate(p).model_dump(mode="json") for p in posts]
    await r.set("popular_posts", json.dumps(data), ex=300)   # expire in 5 minutes
    return data

# Invalidate when data changes
async def on_post_created():
    await r.delete("popular_posts")
```

This is the **cache-aside** pattern. Interview topics: TTLs, invalidation ("there are only two hard things in computer science…"), **cache stampede** (many requests miss at once and hammer the DB; mitigate with locks or early refresh), and never caching per-user data under a shared key.

`functools.lru_cache` works for pure, in-process data (like settings), but it's per worker and never expires.

---

## 9.9 Rate limiting

Protect login endpoints and expensive operations:

```python
# pip install slowapi
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address, storage_uri="redis://localhost:6379")
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.post("/auth/token")
@limiter.limit("5/minute")
def login(request: Request, form: Annotated[OAuth2PasswordRequestForm, Depends()]):
    ...
```

- Use **Redis** storage so limits are shared across workers and servers (in-memory limits are per process).
- Return **429** with a `Retry-After` header.
- Often done at the edge instead (Nginx `limit_req`, API gateway, Cloudflare).
- Algorithms: fixed window, sliding window, token bucket.
- Behind a proxy, the client IP comes from `X-Forwarded-For`; only trust it from your own proxy.

---

## 9.10 Health checks

```python
@app.get("/health", include_in_schema=False)
def liveness():
    return {"status": "ok"}                          # process is up

@app.get("/ready", include_in_schema=False)
def readiness(db: SessionDep):
    db.execute(text("SELECT 1"))                     # dependencies reachable
    return {"status": "ready"}
```

Kubernetes uses **liveness** (restart if failing) and **readiness** (stop sending traffic if failing) probes. Keep liveness cheap; don't make it depend on the database, or a DB blip restarts every pod.

---

## 9.11 Other features worth knowing

- **Custom `APIRoute` classes**: run logic around every route in a router (e.g. log the raw body).
- **`Request.is_disconnected()`**: stop expensive streaming work when the client has gone.
- **`fastapi.concurrency.run_in_threadpool`**: run blocking code from async code.
- **Sub-applications** with `app.mount("/v2", v2_app)`: fully separate apps with their own docs.
- **`WSGIMiddleware`**: mount an existing Flask/Django app inside FastAPI for gradual migration.
- **GraphQL**: via Strawberry (`strawberry.fastapi.GraphQLRouter`).
- **Server-Sent Events** helper: `sse-starlette`.
- **Pagination helpers**: `fastapi-pagination`.
- **Admin panels**: `sqladmin`.

---

## Interview questions for this chapter

**Q: How do you structure a large FastAPI project?**
Split into routers (`APIRouter`) per domain, included in `main.py`; separate Pydantic schemas and SQLAlchemy models; a service layer for business logic so routers stay thin; shared dependencies; config via pydantic-settings; Alembic migrations; tests mirroring the structure. Organise by feature for large codebases.

**Q: What does `APIRouter` give you?**
Grouping of routes with a shared prefix, tags, dependencies and documented responses; routers can be nested and included with extra prefixes (versioning) and dependencies (e.g. admin-only).

**Q: `BackgroundTasks` vs Celery?**
`BackgroundTasks` runs in the same process after the response: simple, no infrastructure, but lost on restart, no retries/scheduling/monitoring. Celery (or ARQ/RQ) uses a broker and separate workers: durable, retryable, scalable. Use Celery for anything important or long-running.

**Q: How do you scale WebSockets across multiple servers?**
In-memory connection lists only cover one process. Use a pub/sub backend (Redis Pub/Sub, NATS, Kafka): every instance subscribes and pushes messages to its own connected clients. Make sure the load balancer supports WebSocket upgrades.

**Q: How do you authenticate WebSockets?**
Browsers can't set custom headers on WebSocket connections, so pass a short-lived token in the query string or use a cookie, validate before `accept()`, and close with code 1008 on failure.

**Q: WebSocket vs SSE?**
SSE is one-way (server → client) over normal HTTP with automatic reconnection: ideal for notifications, progress and LLM token streaming. WebSockets are bidirectional: needed for chat, games, collaboration.

**Q: How would you add caching to an endpoint?**
HTTP caching (Cache-Control, ETag/304) for public data; Redis cache-aside for expensive queries with TTLs and explicit invalidation on writes; consider stampede protection. Never mix users' private data under shared keys.

**Q: How do you implement rate limiting?**
At the edge (gateway/Nginx/Cloudflare) or in-app with slowapi backed by Redis so limits are shared across workers, returning 429 with Retry-After. Key on user ID for authenticated routes, IP for anonymous ones (respecting trusted proxy headers).

**Q: How do you version an API?**
Usually URL prefixes via routers (`/api/v1`, `/api/v2`), only creating a new version for breaking changes, and deprecating old versions with a timeline (`deprecated=True` in docs, Sunset headers).

**Q: Liveness vs readiness probes?**
Liveness: is the process alive (cheap, no external deps); failure → restart. Readiness: can it serve traffic now (DB reachable, warmed up); failure → removed from the load balancer without restarting.
