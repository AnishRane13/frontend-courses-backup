# 1. Foundations

Before FastAPI makes sense, you need the layers underneath it: HTTP, REST, the ASGI standard, and the two libraries FastAPI is built from. Interviewers often start here, because these answers show whether you understand the framework or have only used it.

---

## 1.1 HTTP in one page

HTTP is a **request/response** protocol. A client (browser, mobile app, another server) sends a request; the server sends back exactly one response.

A request has:

| Part | Example | Notes |
|---|---|---|
| **Method** | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` | What you want to do |
| **Path** | `/users/42/posts` | Which resource |
| **Query string** | `?page=2&sort=date` | Options, filters; always strings |
| **Headers** | `Authorization: Bearer abc`, `Content-Type: application/json` | Metadata |
| **Body** | `{"title": "Hello"}` | Data; usually with POST/PUT/PATCH |

A response has a **status code**, **headers** and an optional **body**.

### HTTP methods and their properties

| Method | Purpose | Safe? | Idempotent? | Has body? |
|---|---|---|---|---|
| `GET` | Read a resource | ✅ | ✅ | No (by convention) |
| `POST` | Create / trigger an action | ❌ | ❌ | Yes |
| `PUT` | Replace a resource completely | ❌ | ✅ | Yes |
| `PATCH` | Update part of a resource | ❌ | ❌ (usually) | Yes |
| `DELETE` | Remove a resource | ❌ | ✅ | Rarely |
| `HEAD` | Like GET, headers only | ✅ | ✅ | No |
| `OPTIONS` | Ask what's allowed (used by CORS preflight) | ✅ | ✅ | No |

- **Safe** means it doesn't change anything on the server.
- **Idempotent** means doing it once or ten times has the same effect. `DELETE /posts/5` twice: the post is gone either way. `POST /posts` twice: two posts. This matters for **retries**: a client or proxy can safely retry an idempotent request after a network failure.

### Status codes you must know

| Code | Name | When to use |
|---|---|---|
| **200** | OK | Successful GET/PUT/PATCH |
| **201** | Created | Successful POST that created something |
| **204** | No Content | Success with no body (often DELETE) |
| **301/302/307/308** | Redirects | 307/308 keep the method and body; 301/302 may change POST to GET |
| **400** | Bad Request | The request makes no sense (business rule broken, e.g. "username taken") |
| **401** | Unauthorized | Not logged in / bad or missing credentials (really means *unauthenticated*) |
| **403** | Forbidden | Logged in, but not allowed to do this |
| **404** | Not Found | Resource doesn't exist |
| **405** | Method Not Allowed | Route exists, method doesn't |
| **409** | Conflict | State conflict, e.g. duplicate or version mismatch |
| **422** | Unprocessable Content | Well-formed request, but the data is invalid. **FastAPI's default for validation errors** |
| **429** | Too Many Requests | Rate limited |
| **500** | Internal Server Error | Unhandled exception: a bug |
| **502/503/504** | Bad Gateway / Unavailable / Gateway Timeout | Proxy or upstream problems |

> **Interview trap:** 401 vs 403. 401 = "who are you?" (authentication failed). 403 = "I know who you are, and the answer is no" (authorization failed).

---

## 1.2 REST

REST (Representational State Transfer) is an architectural style, not a protocol. The practical rules:

1. **Resources are nouns**, identified by URLs: `/users`, `/users/42`, `/users/42/posts`.
2. **Methods are verbs**: `GET /users/42`, not `GET /getUser?id=42`.
3. **Stateless**: every request carries everything needed to handle it (e.g. the token). The server doesn't remember the previous request. This is what lets you run many identical server instances behind a load balancer.
4. **Representations**: the same resource can be returned as JSON, XML, HTML. In practice, JSON.
5. **Use status codes properly**, don't return `200` with `{"error": ...}`.

Typical CRUD mapping:

| Action | Method + path | Success code |
|---|---|---|
| List | `GET /posts` | 200 |
| Get one | `GET /posts/{id}` | 200 |
| Create | `POST /posts` | 201 |
| Replace | `PUT /posts/{id}` | 200 |
| Partial update | `PATCH /posts/{id}` | 200 |
| Delete | `DELETE /posts/{id}` | 204 |
| Nested | `GET /users/{id}/posts` | 200 |

---

## 1.3 WSGI vs ASGI

This is the single most important concept for understanding *why* FastAPI exists.

### WSGI (Web Server Gateway Interface), the old standard

- Used by **Flask** and **Django** (classic mode).
- The interface is a **synchronous** function: `app(environ, start_response)`.
- One request occupies one worker (thread or process) for its whole duration. If the handler waits 2 seconds for a database, that worker does nothing else for 2 seconds.
- No native support for long-lived connections like **WebSockets**.

### ASGI (Asynchronous Server Gateway Interface), the modern standard

- The interface is an **async** callable: `async def app(scope, receive, send)`.
- `scope` describes the connection (type `http`/`websocket`/`lifespan`, path, headers…), `receive` gets incoming messages, `send` sends outgoing ones.
- Because it's async, one process can handle **thousands of concurrent connections**: while one request awaits the database, the event loop serves others.
- Supports HTTP, **WebSockets** and **lifespan** (startup/shutdown) events.

```
             WSGI                                     ASGI
  ┌─────────────────────────┐             ┌─────────────────────────────┐
  │ Gunicorn (sync workers) │             │ Uvicorn (event loop)        │
  │  worker 1 → request A   │             │  ┌── request A (awaiting DB) │
  │  worker 2 → request B   │             │  ├── request B (running)     │
  │  worker 3 → (idle)      │             │  ├── request C (awaiting API)│
  └─────────────────────────┘             │  └── WebSocket D (open)      │
   1 worker = 1 request at a time         └─────────────────────────────┘
                                            1 process = many requests
```

**ASGI servers:** Uvicorn (most common), Hypercorn, Granian, Daphne.

---

## 1.4 What FastAPI actually is

FastAPI is a **thin layer that glues two libraries together** and adds a dependency-injection system and automatic documentation:

```
┌────────────────────────────────────────────────────────┐
│                       FastAPI                          │
│  • reads your type hints                               │
│  • dependency injection (Depends)                      │
│  • OpenAPI schema + Swagger UI / ReDoc                 │
│  • security utilities (OAuth2, API keys…)              │
├──────────────────────────┬─────────────────────────────┤
│        Starlette         │          Pydantic           │
│  (the web part)          │  (the data part)            │
│  • ASGI app & routing    │  • validation               │
│  • Request / Response    │  • parsing / type coercion  │
│  • middleware            │  • serialization to JSON    │
│  • WebSockets            │  • JSON Schema generation   │
│  • background tasks      │                             │
│  • static files, test    │                             │
│    client, templates     │                             │
└──────────────────────────┴─────────────────────────────┘
                 runs on an ASGI server (Uvicorn)
```

- `FastAPI` is a subclass of `starlette.applications.Starlette`. Anything Starlette can do, FastAPI can do.
- `fastapi.Request`, `fastapi.responses.JSONResponse`, `fastapi.middleware.cors.CORSMiddleware`, `fastapi.testclient.TestClient`… are mostly **re-exports from Starlette**, for convenience.
- Pydantic (written in Rust at its core since v2) does the heavy lifting of validating input and serializing output.

### Why is it called "fast"?

Two meanings, and you should mention both in interviews:

1. **Runtime performance**: it's built on ASGI and Starlette, so it's among the fastest Python frameworks, comparable to Node.js and Go frameworks for I/O-bound work. (It's still Python: CPU-heavy work is not magically faster.)
2. **Development speed**: type hints give you validation, editor autocompletion, serialization and interactive docs from a single declaration, so you write much less code.

### Key features (the "elevator pitch")

- Based on **standard Python type hints**: no new syntax to learn.
- **Automatic validation** of requests, with clear 422 errors.
- **Automatic serialization** of responses, including filtering via `response_model`.
- **Automatic interactive docs**: Swagger UI at `/docs`, ReDoc at `/redoc`, raw schema at `/openapi.json`.
- **Dependency injection** built in.
- **Async-first**, but sync functions work too.
- Standards-based: **OpenAPI** and **JSON Schema**.

### FastAPI vs Flask vs Django

| | FastAPI | Flask | Django (+ DRF) |
|---|---|---|---|
| Interface | ASGI | WSGI | WSGI (ASGI partially) |
| Async | First-class | Limited | Partial |
| Validation | Built in (Pydantic) | Extensions (Marshmallow…) | Serializers (DRF) |
| API docs | Automatic | Extensions | Extensions |
| ORM | Bring your own (SQLAlchemy, SQLModel…) | Bring your own | Built in |
| Admin panel, auth, etc. | Bring your own | Bring your own | Built in ("batteries included") |
| Best for | APIs, microservices, ML serving, real-time | Small apps, flexibility | Large full-stack apps with admin, CMS-like needs |

---

## 1.5 Your first app, explained line by line

```python
from fastapi import FastAPI

app = FastAPI()                       # 1. Create the ASGI application


@app.get("/")                         # 2. Register a "path operation": GET /
def read_root():                      # 3. The "path operation function"
    return {"message": "Hello World"} # 4. Return a dict → FastAPI converts it to JSON
```

1. `app` is an ASGI callable. Uvicorn calls it for every request.
2. The decorator registers the function for **method** `GET` and **path** `/`. In FastAPI's vocabulary, the method + path pair is an **operation**, and the decorator is a **path operation decorator**.
3. The function can be `def` or `async def` (see [chapter 5](05-async-and-concurrency.md)).
4. Return almost anything: dict, list, Pydantic model, ORM object (with a `response_model`), string, number. FastAPI converts it with `jsonable_encoder` and wraps it in a `JSONResponse`.

### Running it

```bash
# Development: auto-reload on code changes
fastapi dev main.py

# Production-style
fastapi run main.py

# Or call Uvicorn directly
uvicorn main:app --reload        # "main" = file main.py, "app" = the variable
```

The `fastapi` command comes from `fastapi-cli`, installed with `pip install "fastapi[standard]"`. That extra also installs Uvicorn, `httpx` (for the test client), `jinja2`, `python-multipart` (forms and uploads) and `email-validator`.

### The automatic docs

| URL | What it is |
|---|---|
| `/docs` | **Swagger UI**: interactive; you can send requests from the browser, including with auth |
| `/redoc` | **ReDoc**: read-only, nicer for reading |
| `/openapi.json` | The raw **OpenAPI 3** schema. Tools generate TypeScript clients, Postman collections, etc. from this |

You can disable them in production: `FastAPI(docs_url=None, redoc_url=None, openapi_url=None)`.

---

## 1.6 What happens during one request

Understanding this flow lets you reason about where a bug can be.

```
Client
  │   HTTP request
  ▼
Uvicorn (ASGI server)  ── parses raw bytes into an ASGI "scope" + messages
  │
  ▼
Middleware stack (outermost first)
  │   e.g. ServerErrorMiddleware → CORS → GZip → your custom middleware
  │   → ExceptionMiddleware (turns HTTPException into responses)
  ▼
Router  ── matches method + path, in the order routes were added
  │       no match → 404; path matches but method doesn't → 405
  ▼
FastAPI route handler
  │  1. Resolve dependencies (Depends), in order, with caching
  │  2. Read path/query/header/cookie/body values
  │  3. Validate & convert them with Pydantic  ── invalid → 422 RequestValidationError
  │  4. Call your function (thread pool if `def`, event loop if `async def`)
  │  5. Validate/filter the return value against response_model
  │  6. Serialize to JSON, build the Response
  ▼
Back out through middleware (in reverse order)
  ▼
Uvicorn sends bytes to the client
  ▼
After the response: background tasks run; `yield` dependency cleanup finishes
```

> **Interview point:** route matching happens **in order of declaration**. If `/users/{user_id}` is declared before `/users/me`, a request to `/users/me` matches the first route and fails validation (`"me"` is not an `int`). Declare fixed paths before parameterised ones.

---

## 1.7 Type hints: the core idea

FastAPI's whole design rests on Python **type hints**. A single annotation gives you four things:

```python
@app.get("/items/{item_id}")
def read_item(item_id: int, q: str | None = None):
    ...
```

From `item_id: int` FastAPI:

1. **Parses**: the URL contains the string `"42"`; you receive the integer `42`.
2. **Validates**: `/items/abc` returns a 422 with a clear message.
3. **Documents**: the OpenAPI schema says `item_id` is an integer.
4. **Helps your editor**: autocomplete and type checking know `item_id` is an `int`.

From `q: str | None = None`: `q` is **optional** (it has a default), it's a **query parameter** (not in the path), and it may be `None`.

### `Annotated`: the recommended style

Since FastAPI 0.95, extra information goes inside `Annotated` instead of the default value:

```python
from typing import Annotated
from fastapi import Query

# Old style (still works)
def search(q: str = Query(default=None, max_length=50)): ...

# Recommended style
def search(q: Annotated[str | None, Query(max_length=50)] = None): ...
```

Why `Annotated` is better:
- The default value is a real Python default, so the function still works when called normally (e.g. in tests).
- You can define the annotation once and reuse it: `CurrentUser = Annotated[User, Depends(get_current_user)]`.
- Type checkers understand it.

---

## Interview questions for this chapter

**Q: What is FastAPI built on?**
Starlette for the web layer (ASGI, routing, requests/responses, middleware, WebSockets) and Pydantic for data validation and serialization. FastAPI adds type-hint-driven parameter parsing, dependency injection and automatic OpenAPI docs on top. It runs on an ASGI server such as Uvicorn.

**Q: What's the difference between WSGI and ASGI?**
WSGI is a synchronous interface: a worker handles one request at a time from start to finish, and it can't handle WebSockets. ASGI is asynchronous: one process can interleave many requests on an event loop while they wait on I/O, and it supports WebSockets and lifespan events. Flask and classic Django use WSGI; FastAPI and Starlette use ASGI.

**Q: Why is FastAPI fast?**
Runtime: ASGI and async I/O let one process serve many concurrent requests; Starlette is lightweight; Pydantic v2's core is written in Rust. Development: type hints produce validation, serialization and docs automatically. Note that it doesn't speed up CPU-bound Python code.

**Q: What's the difference between PUT and PATCH?**
PUT replaces the whole resource (send every field); it's idempotent. PATCH changes only the fields you send. In FastAPI you typically implement PATCH with a schema whose fields are all optional, and `model_dump(exclude_unset=True)` to update only what the client sent.

**Q: What does "idempotent" mean and why does it matter?**
Repeating the request has the same effect as doing it once (GET, PUT, DELETE). It matters for retries: clients and proxies can retry idempotent requests safely after a timeout. For non-idempotent operations like payments, APIs often accept an `Idempotency-Key` header so retries don't double-charge.

**Q: 401 vs 403?**
401: not authenticated (missing/invalid credentials). 403: authenticated but not permitted.

**Q: What status code does FastAPI return for invalid input, and why that one?**
422 Unprocessable Content: the request was syntactically fine (valid JSON, matching route) but the data failed validation.

**Q: Why does route order matter?**
Routes are matched in the order they're registered. A parameterised route like `/users/{id}` declared before `/users/me` will capture `/users/me`. Fixed paths must come first.

**Q: What are `/docs`, `/redoc` and `/openapi.json`?**
Swagger UI (interactive), ReDoc (read-only) and the raw OpenAPI schema generated from your routes, type hints and Pydantic models. The schema can be used to generate client SDKs.

**Q: When would you choose Django over FastAPI?**
When you need what Django includes out of the box: an admin panel, built-in auth and sessions, ORM with migrations, forms, a large ecosystem of plugins, and a server-rendered full-stack app. FastAPI is better suited to APIs, microservices, async/real-time workloads and ML model serving.
