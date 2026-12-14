# 4. Dependency Injection

Dependency injection (DI) is FastAPI's most powerful feature and the one interviewers probe hardest. Once you understand it, auth, database sessions, pagination, permissions, settings and testing all become the same pattern.

---

## 4.1 The idea

**Dependency injection** means a function *declares* what it needs, and something else (the framework) *provides* it. The function doesn't create its own database connection or look up the current user; it receives them.

```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

def common_params(q: str | None = None, skip: int = 0, limit: int = 100) -> dict:
    return {"q": q, "skip": skip, "limit": limit}

@app.get("/items")
def read_items(commons: Annotated[dict, Depends(common_params)]):
    return commons

@app.get("/users")
def read_users(commons: Annotated[dict, Depends(common_params)]):
    return commons
```

When a request arrives, FastAPI:
1. Sees `Depends(common_params)`.
2. Inspects `common_params`'s own parameters (`q`, `skip`, `limit`) and fills them from the request, **with the same rules as an endpoint**: validation, defaults, docs.
3. Calls it and passes the result as `commons`.

**Note:** you pass the function itself (`Depends(common_params)`), not its result (`Depends(common_params())`). FastAPI calls it for you.

### Why DI matters

| Benefit | Example |
|---|---|
| **Reuse** | Pagination, auth, DB session written once, used in 50 endpoints |
| **Separation of concerns** | Endpoint contains business logic only; "how do I get a DB session / the user" lives elsewhere |
| **Testability** | Swap the real dependency for a fake in tests with `app.dependency_overrides` |
| **Automatic docs** | Parameters used inside dependencies appear in OpenAPI; security dependencies add the "Authorize" button |
| **Resource management** | `yield` dependencies guarantee cleanup (close the session) even on errors |

---

## 4.2 Type aliases with `Annotated`

Repeating `Annotated[Session, Depends(get_db)]` everywhere is noisy. Define it once:

```python
SessionDep = Annotated[Session, Depends(get_db)]
CurrentUser = Annotated[User, Depends(get_current_user)]

@app.get("/me")
def me(user: CurrentUser):
    return user

@app.post("/posts")
def create_post(post: PostCreate, db: SessionDep, user: CurrentUser):
    ...
```

This is the idiomatic style in modern FastAPI code.

---

## 4.3 What can be a dependency

Anything **callable**: a function, an `async` function, a class, or an instance with `__call__`.

### Classes as dependencies

```python
class Pagination:
    def __init__(self, skip: int = 0, limit: int = 100):
        self.skip = skip
        self.limit = limit

@app.get("/items")
def items(page: Annotated[Pagination, Depends()]):     # Depends() with no arg → uses the type
    return {"skip": page.skip, "limit": page.limit}
```

`Depends()` with no argument means "call the annotated type", here `Pagination(skip=..., limit=...)`. You get attribute access and autocompletion.

### Parameterised dependencies (callable instances)

When the dependency needs configuration, build a class whose **instances** are callable:

```python
class RoleChecker:
    def __init__(self, allowed: set[str]):
        self.allowed = allowed

    def __call__(self, user: CurrentUser) -> User:
        if user.role not in self.allowed:
            raise HTTPException(status.HTTP_403_FORBIDDEN, "Not enough permissions")
        return user

require_admin = RoleChecker({"admin"})
require_editor = RoleChecker({"admin", "editor"})

@app.delete("/posts/{post_id}")
def delete_post(post_id: int, user: Annotated[User, Depends(require_editor)]):
    ...
```

A function factory works too:

```python
def require_role(*roles: str):
    def checker(user: CurrentUser) -> User:
        if user.role not in roles:
            raise HTTPException(403, "Forbidden")
        return user
    return checker

@app.get("/admin", dependencies=[Depends(require_role("admin"))])
def admin_panel(): ...
```

---

## 4.4 Sub-dependencies (the dependency graph)

Dependencies can depend on other dependencies. FastAPI builds and resolves the whole tree:

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

def get_token(authorization: Annotated[str, Header()]) -> str:
    scheme, _, token = authorization.partition(" ")
    if scheme.lower() != "bearer" or not token:
        raise HTTPException(401, "Invalid auth header")
    return token

def get_current_user(token: Annotated[str, Depends(get_token)], db: SessionDep) -> User:
    user = lookup_user_by_token(db, token)
    if not user:
        raise HTTPException(401, "Invalid token")
    return user

def get_active_user(user: Annotated[User, Depends(get_current_user)]) -> User:
    if not user.is_active:
        raise HTTPException(403, "Inactive user")
    return user

@app.get("/me")
def me(user: Annotated[User, Depends(get_active_user)], db: SessionDep):
    ...
```

```
me
├── get_active_user
│   └── get_current_user
│       ├── get_token  ← Header "Authorization"
│       └── get_db     ─┐
└── get_db  ────────────┘  same instance (cached per request)
```

### Caching within a request

If the same dependency appears multiple times in one request's tree (like `get_db` above), FastAPI calls it **once** and reuses the result. That's why the endpoint and `get_current_user` share one database session, and one transaction.

To force a fresh call each time: `Depends(get_value, use_cache=False)`.

The cache lives for **one request only**. Nothing is shared between requests (for app-wide sharing, see lifespan state in [chapter 8](08-errors-middleware-lifespan.md) or `lru_cache`).

---

## 4.5 Dependencies with `yield`: setup and teardown

```python
def get_db():
    db = SessionLocal()       # 1. setup: runs before the endpoint
    try:
        yield db              # 2. the value injected into the endpoint
    finally:
        db.close()            # 3. teardown: runs after the endpoint has finished, even on error
```

This is like a context manager. It's the standard pattern for:
- database sessions
- opening/closing files or network clients per request
- timing or tracing a request
- acquiring and releasing a lock

### Transactions with `yield`

```python
def get_db_transaction():
    db = SessionLocal()
    try:
        yield db
        db.commit()           # endpoint succeeded → commit
    except Exception:
        db.rollback()         # endpoint raised → roll back
        raise                 # ⚠️ always re-raise
    finally:
        db.close()
```

**Rules for `yield` dependencies:**
1. **Re-raise exceptions you catch.** If you catch an exception after `yield` and swallow it, the client would get no proper error response. Since FastAPI 0.110, catching without re-raising causes a server error by design. Use `finally` for cleanup, and `except ...: ...; raise` when you need to react.
2. **You can raise `HTTPException` before `yield`** (e.g. auth failed). After `yield`, the response is already decided by the endpoint, so raising there doesn't change what the client gets.
3. **Don't use a yielded resource in a `BackgroundTask`.** The dependency's cleanup (e.g. `db.close()`) may already have run by the time the background task executes. Open a new session inside the background task instead.

### Async `yield` dependencies

```python
async def get_http_client():
    async with httpx.AsyncClient(timeout=10) as client:
        yield client
```

(For a client shared across *all* requests, create it once in the lifespan instead of per request; see chapter 8.)

---

## 4.6 Dependencies whose result you don't need

Sometimes a dependency only needs to **run** (to check something or raise), and you don't need its return value:

```python
def verify_api_key(x_api_key: Annotated[str, Header()]):
    if x_api_key != settings.api_key:
        raise HTTPException(401, "Invalid API key")

# On one route
@app.get("/internal/stats", dependencies=[Depends(verify_api_key)])
def stats(): ...

# On every route of a router
router = APIRouter(prefix="/admin", dependencies=[Depends(require_admin)])

# On every route in the whole app
app = FastAPI(dependencies=[Depends(verify_api_key)])
```

Order of execution: app-level dependencies, then router-level, then decorator `dependencies=[...]`, then the function's parameters.

---

## 4.7 `Security` and scopes

`Security` is `Depends` plus OAuth2 **scopes**:

```python
from fastapi import Security
from fastapi.security import SecurityScopes

def get_current_user(security_scopes: SecurityScopes, token: Annotated[str, Depends(oauth2_scheme)]):
    payload = decode(token)
    token_scopes = payload.get("scopes", [])
    for scope in security_scopes.scopes:
        if scope not in token_scopes:
            raise HTTPException(403, "Not enough permissions")
    ...

@app.get("/posts")
def read_posts(user: Annotated[User, Security(get_current_user, scopes=["posts:read"])]): ...
```

See [chapter 7](07-security-and-auth.md) for the full auth picture.

---

## 4.8 Overriding dependencies (testing)

This is DI's biggest practical payoff:

```python
from fastapi.testclient import TestClient

def fake_current_user():
    return User(id=1, username="test", role="admin", is_active=True)

app.dependency_overrides[get_current_user] = fake_current_user
app.dependency_overrides[get_db] = get_test_db        # SQLite / test Postgres

client = TestClient(app)
assert client.get("/me").json()["username"] == "test"

app.dependency_overrides.clear()                      # reset after tests
```

The override is matched by **the original function object**, wherever it appears in the graph, even deep inside sub-dependencies. You don't change any application code. See [chapter 10](10-testing.md).

---

## 4.9 Async vs sync dependencies

Same rules as endpoints (chapter 5):
- `def` dependency → runs in the **thread pool**.
- `async def` dependency → runs on the **event loop**; must not block.

You can freely mix: a `def` endpoint can depend on an `async def` dependency and vice versa.

---

## 4.10 Common patterns, all built with dependencies

| Need | Dependency |
|---|---|
| DB session per request | `get_db` with `yield` |
| Current user | `get_current_user` (decodes JWT, loads user) |
| Permissions | `require_role("admin")`, `RoleChecker(...)` |
| Resource ownership | `get_post_or_404` + check `post.user_id == user.id` |
| Pagination / filtering / sorting | `Pagination` class or a query-param model |
| Settings | `get_settings` with `@lru_cache` |
| Feature flags | `require_feature("new_editor")` |
| Rate limiting | dependency that checks Redis counters |
| Request ID / tenant | dependency reading a header |

### "Get or 404" dependency

Removes repetition from every `/posts/{post_id}` route:

```python
def get_post_or_404(post_id: int, db: SessionDep) -> Post:
    post = db.get(Post, post_id)
    if post is None:
        raise HTTPException(404, "Post not found")
    return post

PostDep = Annotated[Post, Depends(get_post_or_404)]

def get_owned_post(post: PostDep, user: CurrentUser) -> Post:
    if post.user_id != user.id:
        raise HTTPException(403, "Not your post")
    return post

@app.get("/posts/{post_id}")
def read_post(post: PostDep):
    return post

@app.delete("/posts/{post_id}", status_code=204)
def delete_post(post: Annotated[Post, Depends(get_owned_post)], db: SessionDep):
    db.delete(post)
    db.commit()
```

`post_id` is a path parameter of the *dependency*, and FastAPI still reads it from the path. This is a pattern that impresses interviewers: authorization lives in one reusable, testable place.

---

## Interview questions for this chapter

**Q: What is dependency injection in FastAPI?**
A way for endpoints (and other dependencies) to declare what they need with `Depends(callable)`. FastAPI resolves the dependency graph per request: it reads the callables' parameters from the request, calls them, caches results within the request, and passes the results in. It's used for DB sessions, auth, permissions, pagination, settings, and makes testing easy via overrides.

**Q: How does dependency caching work?**
Within a single request, a dependency used multiple times in the tree is called once and its result reused (e.g. one DB session shared by the endpoint and `get_current_user`). It's not shared across requests. Disable with `use_cache=False`.

**Q: What's a `yield` dependency and when do you use it?**
A generator dependency: code before `yield` is setup, the yielded value is injected, code after `yield` (ideally in `finally`) is teardown that runs after the endpoint finishes, even on error. Used for DB sessions, transactions, clients, locks.

**Q: What happens if you catch an exception in a `yield` dependency and don't re-raise it?**
The exception is swallowed, so FastAPI can't produce a proper error response; modern FastAPI treats this as a bug and raises an error. Always re-raise after handling (e.g. rollback, then `raise`).

**Q: Why shouldn't a background task use the DB session from `get_db`?**
The session's teardown (`close()`) may run before the background task executes, so the task would use a closed session. Create a new session inside the task.

**Q: How do you apply a dependency to every route in a router or app?**
`APIRouter(dependencies=[Depends(...)])` or `FastAPI(dependencies=[Depends(...)])`, or per route with the decorator's `dependencies=[...]` when you don't need the return value.

**Q: How do you write a dependency that takes arguments, like a role check?**
A class with `__init__` storing the arguments and `__call__` doing the check (`Depends(RoleChecker({"admin"}))`), or a factory function that returns an inner dependency function.

**Q: How do you mock the current user in tests?**
`app.dependency_overrides[get_current_user] = lambda: fake_user`. The override replaces the function wherever it appears in the dependency graph, without touching app code.

**Q: `Depends` vs `Security`?**
`Security` is `Depends` with OAuth2 scopes. The required scopes are collected through the dependency tree and available via `SecurityScopes`, and they're documented in OpenAPI.

**Q: Can a dependency read path/query parameters?**
Yes. A dependency's parameters are resolved exactly like an endpoint's, so `def get_post_or_404(post_id: int, ...)` reads `post_id` from the path of the route using it.
