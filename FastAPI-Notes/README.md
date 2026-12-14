# FastAPI: From Basics to Advanced

A complete study guide for FastAPI, written for someone preparing to work (or interview) at the level of a full-stack developer with about 3 years of experience.

Each file covers one area in depth: the **theory** (why it works the way it does), **code** you can run, the **mistakes** people commonly make, and **interview questions** at the end. Read them in order the first time; later, jump to whichever topic you need.

All code uses current practice: **Python 3.10+**, **FastAPI 0.115+**, **Pydantic v2**, **SQLAlchemy 2.0** and the `Annotated` style for parameters.

---

## Reading order

| # | File | What you'll learn |
|---|------|-------------------|
| 1 | [01-foundations.md](01-foundations.md) | HTTP, REST, ASGI vs WSGI, what FastAPI is built on (Starlette + Pydantic), your first app, how a request flows through FastAPI |
| 2 | [02-requests-and-responses.md](02-requests-and-responses.md) | Path, query, body, header, cookie, form and file parameters; response models; status codes; response classes |
| 3 | [03-pydantic.md](03-pydantic.md) | Pydantic v2 in depth: models, validation, `Field`, validators, serialization, `from_attributes`, settings |
| 4 | [04-dependency-injection.md](04-dependency-injection.md) | `Depends`, sub-dependencies, `yield` dependencies, caching, class dependencies, global dependencies, overriding |
| 5 | [05-async-and-concurrency.md](05-async-and-concurrency.md) | Event loop, `async def` vs `def`, thread pool, blocking code, `asyncio.gather`, when async actually helps |
| 6 | [06-databases.md](06-databases.md) | SQLAlchemy 2.0 (sync and async), sessions, relationships, N+1 queries, transactions, Alembic migrations, SQLModel |
| 7 | [07-security-and-auth.md](07-security-and-auth.md) | Password hashing, OAuth2 password flow, JWT, refresh tokens, scopes/roles, API keys, cookies vs headers, CORS, CSRF |
| 8 | [08-errors-middleware-lifespan.md](08-errors-middleware-lifespan.md) | `HTTPException`, custom exception handlers, middleware, CORS middleware, lifespan events, application state |
| 9 | [09-structuring-and-advanced-features.md](09-structuring-and-advanced-features.md) | `APIRouter` and project layout, settings, background tasks, WebSockets, streaming, file uploads, OpenAPI customisation, pagination, caching, rate limiting |
| 10 | [10-testing.md](10-testing.md) | `TestClient`, pytest fixtures, dependency overrides, test databases, async tests, mocking |
| 11 | [11-deployment-and-performance.md](11-deployment-and-performance.md) | Uvicorn/Gunicorn workers, Docker, reverse proxies, HTTPS, environment config, logging, monitoring, performance tuning |
| 12 | [12-interview-questions.md](12-interview-questions.md) | 100+ interview questions with model answers, from basic to senior-level design questions |

---

## How to study this

1. **First pass:** read files 1 to 11 in order. Type out and run the code examples instead of only reading them; you remember what you've broken and fixed.
2. **Second pass:** read the "Interview questions" at the end of each file and answer them out loud *before* reading the answer.
3. **Final pass:** go through [12-interview-questions.md](12-interview-questions.md). If an answer surprises you, go back to that topic's file.

### What interviewers expect at ~3 years of experience

At this level, interviewers don't just ask "what is a path parameter?". They expect you to:

- **Explain why**, not just how: why FastAPI is fast, why `async def` can make things *slower*, why the dependency system exists.
- **Know the trade-offs**: sync vs async database drivers, JWT vs sessions, offset vs cursor pagination.
- **Debug from symptoms**: "Requests hang under load" → blocking call inside `async def`. "422 errors" → request doesn't match the schema.
- **Design**: structure a real project, handle auth, migrations, testing and deployment end to end.
- **Connect frontend and backend**: CORS, cookies, tokens, error formats your React/Vue app can consume.

Every file is written with these in mind.

---

## Quick reference: a complete small app

If you only have five minutes, this one file touches most of what the guide covers:

```python
from contextlib import asynccontextmanager
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException, Query, status
from pydantic import BaseModel, Field


# ---------- Schemas (Pydantic) ----------
class ItemCreate(BaseModel):
    name: str = Field(min_length=1, max_length=50)
    price: float = Field(gt=0)


class ItemOut(ItemCreate):
    id: int


# ---------- Fake database ----------
db: dict[int, ItemOut] = {}


# ---------- Lifespan: runs once at startup and shutdown ----------
@asynccontextmanager
async def lifespan(app: FastAPI):
    print("Starting up")      # e.g. open DB pool, load ML model
    yield
    print("Shutting down")    # e.g. close DB pool


app = FastAPI(title="Items API", lifespan=lifespan)


# ---------- Dependency ----------
def pagination(
    skip: Annotated[int, Query(ge=0)] = 0,
    limit: Annotated[int, Query(ge=1, le=100)] = 10,
) -> dict:
    return {"skip": skip, "limit": limit}


Pagination = Annotated[dict, Depends(pagination)]


# ---------- Routes ----------
@app.get("/items", response_model=list[ItemOut])
def list_items(page: Pagination):
    items = list(db.values())
    return items[page["skip"] : page["skip"] + page["limit"]]


@app.get("/items/{item_id}", response_model=ItemOut)
def get_item(item_id: int):
    if item_id not in db:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Item not found")
    return db[item_id]


@app.post("/items", response_model=ItemOut, status_code=status.HTTP_201_CREATED)
def create_item(item: ItemCreate):
    new_id = max(db, default=0) + 1
    db[new_id] = ItemOut(id=new_id, **item.model_dump())
    return db[new_id]
```

Run it with `fastapi dev main.py` and open http://localhost:8000/docs.
