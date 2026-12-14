# 10. Testing

FastAPI is unusually pleasant to test: the `TestClient` calls your app in-process (no running server), and dependency overrides let you swap databases and users without touching application code.

```bash
pip install pytest httpx        # httpx powers TestClient; included in fastapi[standard]
```

---

## 10.1 The test pyramid for an API

| Level | What | Speed | Example |
|---|---|---|---|
| **Unit** | A function in isolation | Very fast | `hash_password`, a Pydantic validator, a service function with a fake repo |
| **Integration / API** | Endpoints through `TestClient`, real (test) database | Fast | `POST /posts` creates a row and returns 201 |
| **End-to-end** | Real deployed stack, often with the frontend | Slow | Playwright test logs in and creates a post |

Most of a FastAPI test suite should be **API tests**: they test routing, validation, auth, DB and serialization together, and still run in milliseconds.

---

## 10.2 First test

```python
# tests/test_main.py
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_health():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}

def test_validation_error():
    response = client.post("/posts", json={"content": "missing title"})
    assert response.status_code == 422
    assert response.json()["detail"][0]["loc"] == ["body", "title"]
```

`TestClient` has the same API as `requests`/`httpx`: `.get`, `.post(json=..., data=..., files=..., headers=..., params=..., cookies=...)`.

Test functions are plain `def` even if your endpoints are `async def`: the client handles the event loop.

**Lifespan:** startup/shutdown code runs only when the client is used as a context manager:

```python
def test_with_lifespan():
    with TestClient(app) as client:          # runs lifespan startup
        assert client.get("/").status_code == 200
                                             # shutdown runs here
```

---

## 10.3 A real setup: test database with fixtures

The standard pattern: a separate database, recreated for the test session, with each test inside a transaction that's rolled back, so tests don't affect each other.

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool

from app.main import app
from app.database import Base, get_db

# In-memory SQLite shared across connections (StaticPool) for speed.
# For Postgres-specific features, use a real test Postgres (e.g. Docker / testcontainers).
engine = create_engine(
    "sqlite://",
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)
TestingSessionLocal = sessionmaker(bind=engine, autoflush=False, expire_on_commit=False)


@pytest.fixture(scope="session", autouse=True)
def create_tables():
    Base.metadata.create_all(engine)
    yield
    Base.metadata.drop_all(engine)


@pytest.fixture
def db_session():
    """Each test runs inside a transaction that is rolled back afterwards."""
    connection = engine.connect()
    transaction = connection.begin()
    session = TestingSessionLocal(bind=connection, join_transaction_mode="create_savepoint")
    try:
        yield session
    finally:
        session.close()
        transaction.rollback()
        connection.close()


@pytest.fixture
def client(db_session):
    def override_get_db():
        yield db_session

    app.dependency_overrides[get_db] = override_get_db
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()
```

`join_transaction_mode="create_savepoint"` lets your app code call `commit()` normally; the commits become savepoints inside the outer transaction, and everything is still rolled back at the end.

Simpler alternative: `drop_all`/`create_all` per test (slower, but obviously isolated).

---

## 10.4 Factories and auth fixtures

```python
# tests/conftest.py (continued)
from app.models import User, Post
from app.core.security import hash_password, create_access_token

@pytest.fixture
def user(db_session) -> User:
    u = User(username="alice", email="alice@example.com", hashed_password=hash_password("secret123"))
    db_session.add(u)
    db_session.commit()
    return u

@pytest.fixture
def auth_headers(user) -> dict:
    return {"Authorization": f"Bearer {create_access_token(user.id)}"}

@pytest.fixture
def make_post(db_session, user):
    def _make(**kwargs) -> Post:
        data = {"title": "Title", "content": "Content", "user_id": user.id} | kwargs
        post = Post(**data)
        db_session.add(post)
        db_session.commit()
        return post
    return _make
```

For bigger projects, **factory_boy** or **polyfactory** generate realistic objects.

### Tests using them

```python
def test_create_post(client, auth_headers):
    r = client.post("/posts", json={"title": "Hello", "content": "World"}, headers=auth_headers)
    assert r.status_code == 201
    body = r.json()
    assert body["title"] == "Hello"
    assert body["author"]["username"] == "alice"
    assert "hashed_password" not in body["author"]          # response_model filtering works

def test_create_post_requires_auth(client):
    r = client.post("/posts", json={"title": "Hello", "content": "World"})
    assert r.status_code == 401

def test_cannot_delete_others_post(client, db_session, make_post, auth_headers):
    bob = User(username="bob", email="bob@example.com", hashed_password="x")
    db_session.add(bob)
    db_session.commit()
    post = make_post(user_id=bob.id)                         # bob's post

    r = client.delete(f"/posts/{post.id}", headers=auth_headers)   # logged in as alice
    assert r.status_code == 403

def test_list_posts_newest_first(client, make_post):
    make_post(title="old")
    make_post(title="new")
    titles = [p["title"] for p in client.get("/posts").json()]
    assert titles[0] == "new"

def test_post_not_found(client):
    assert client.get("/posts/9999").status_code == 404
```

### Parametrize for many cases

```python
@pytest.mark.parametrize("payload, field", [
    ({"content": "x"}, "title"),
    ({"title": "x"}, "content"),
    ({"title": "", "content": "x"}, "title"),
    ({"title": "x" * 101, "content": "x"}, "title"),
])
def test_post_validation(client, auth_headers, payload, field):
    r = client.post("/posts", json=payload, headers=auth_headers)
    assert r.status_code == 422
    assert r.json()["detail"][0]["loc"][-1] == field
```

---

## 10.5 Overriding dependencies

Skip real auth entirely when a test isn't about auth:

```python
from app.dependencies import get_current_user

def test_admin_only_route(client):
    app.dependency_overrides[get_current_user] = lambda: User(id=1, username="admin", role="admin")
    assert client.get("/admin/stats").status_code == 200
```

Override settings:

```python
from app.config import get_settings, Settings

app.dependency_overrides[get_settings] = lambda: Settings(database_url="sqlite://", feature_x=True)
```

Always clear overrides afterwards (the `client` fixture does it), or tests leak into each other.

---

## 10.6 Mocking external services

Don't call real payment providers, email servers or third-party APIs in tests.

```python
from unittest.mock import patch

def test_register_sends_email(client):
    with patch("app.routers.users.send_welcome_email") as mock_send:
        r = client.post("/users", json={"username": "c", "email": "c@example.com", "password": "secret123"})
    assert r.status_code == 201
    mock_send.assert_called_once()
```

Patch where the function is **used** (`app.routers.users.send_welcome_email`), not where it's defined.

For HTTP calls made with `httpx`, **respx** mocks responses:

```python
import respx, httpx

@respx.mock
def test_weather(client):
    respx.get("https://api.weather.example/today").mock(return_value=httpx.Response(200, json={"temp": 30}))
    assert client.get("/weather").json()["temp"] == 30
```

Background tasks run synchronously inside `TestClient` after the response, so you can assert their side effects right after the request.

---

## 10.7 Async tests

Needed when the test itself must `await` things (e.g. an async DB session or async fixtures):

```python
# pip install anyio    (pytest plugin included)  — or pytest-asyncio
import pytest
from httpx import ASGITransport, AsyncClient
from app.main import app

@pytest.mark.anyio
async def test_root_async():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        r = await ac.get("/")
    assert r.status_code == 200
```

`ASGITransport` doesn't run the lifespan; use `asgi-lifespan`'s `LifespanManager` if your app needs startup code in async tests.

---

## 10.8 Testing WebSockets

```python
def test_chat(client):
    with client.websocket_connect("/ws/chat/general?token=valid") as ws:
        ws.send_text("hi")
        assert "hi" in ws.receive_text()
```

---

## 10.9 Coverage, CI and good habits

```bash
pip install pytest-cov
pytest --cov=app --cov-report=term-missing
```

- Run tests in **CI** (GitHub Actions/GitLab CI) on every pull request, with a real Postgres service container if you use Postgres features.
- Test the **unhappy paths**: 401, 403, 404, 409, 422. Bugs live there.
- Test **authorization** for every resource endpoint (user A can't touch user B's data).
- Keep tests **independent**: no reliance on order or on data left by other tests.
- Name tests by behaviour: `test_cannot_delete_others_post`.
- Also run linters/type checkers in CI: `ruff`, `mypy`/`pyright`.

---

## Interview questions for this chapter

**Q: How do you test a FastAPI app?**
With pytest and `TestClient` (built on httpx), calling endpoints in-process. Use fixtures for a test database and authenticated users, `app.dependency_overrides` to swap the DB session/current user/settings, mocks for external services, and run it in CI.

**Q: How do you use a separate database for tests?**
Override `get_db` with a dependency yielding a session bound to a test database (SQLite in memory or a disposable Postgres). Create tables once per session; isolate each test with a rolled-back transaction or recreated tables.

**Q: How do you test protected endpoints?**
Either create a real user and token in fixtures and send the Authorization header (tests the full auth path), or override `get_current_user` to return a fake user when the test is about something else.

**Q: Does `TestClient` run startup/shutdown code?**
Only when used as a context manager (`with TestClient(app) as client:`).

**Q: How do you test async code that needs `await` in the test?**
`httpx.AsyncClient` with `ASGITransport(app=app)` inside an async test marked with `@pytest.mark.anyio` (or pytest-asyncio).

**Q: Where do you patch a function with `unittest.mock.patch`?**
Where it's looked up (the module that imports and uses it), not where it's defined.

**Q: What would you test for a "create post" endpoint?**
Success (201, body shape, DB row created, sensitive fields not exposed), validation errors (422 for missing/too long fields), unauthenticated (401), banned/forbidden users (403), and that the author is the current user, not something the client can set.

**Q: SQLite or Postgres for tests?**
SQLite in memory is fast and simple but behaves differently (types, constraints, JSON, concurrency). If you rely on Postgres features, test against Postgres (Docker service in CI, testcontainers); many teams use SQLite for quick unit runs and Postgres in CI.
