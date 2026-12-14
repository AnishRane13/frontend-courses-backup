# 6. Databases

FastAPI has no built-in ORM: you choose. The standard choice is **SQLAlchemy 2.0** (optionally through **SQLModel**), with **Alembic** for migrations. This chapter covers both sync and async setups, relationships, the N+1 problem, transactions and migrations.

---

## 6.1 The layers

```
Endpoint  ── uses ──►  Pydantic schemas  (API shape: PostCreate, PostOut)
    │
    ▼
Session   ── unit of work: tracks objects, sends SQL on flush/commit
    │
    ▼
Engine    ── owns the connection pool
    │
    ▼
Driver    ── psycopg / asyncpg / sqlite3 / pymysql…
    │
    ▼
Database
```

- **Engine**: create **once** per app. It manages a **pool** of connections.
- **Session**: create **one per request**, close it afterwards. It's not thread-safe and should never be shared between requests.
- **Models** (SQLAlchemy) describe **tables**. **Schemas** (Pydantic) describe the **API**. Keep them separate: the API contract shouldn't change every time you add a column, and you must never accidentally expose a column like `hashed_password`.

---

## 6.2 Sync setup (SQLAlchemy 2.0)

```python
# database.py
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, sessionmaker

DATABASE_URL = "postgresql+psycopg://user:pass@localhost:5432/blog"
# SQLite: "sqlite:///./blog.db" with connect_args={"check_same_thread": False}

engine = create_engine(
    DATABASE_URL,
    pool_size=10,          # connections kept open
    max_overflow=20,       # extra connections allowed under load
    pool_pre_ping=True,    # test connections before use (handles DB restarts / idle drops)
    pool_recycle=1800,     # recycle connections older than 30 min
)

SessionLocal = sessionmaker(bind=engine, autoflush=False, expire_on_commit=False)

class Base(DeclarativeBase):
    pass

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### Models in 2.0 style

```python
# models.py
from datetime import datetime, UTC
from sqlalchemy import String, Text, ForeignKey, DateTime, func
from sqlalchemy.orm import Mapped, mapped_column, relationship

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(String(50), unique=True, index=True)
    email: Mapped[str] = mapped_column(String(120), unique=True)
    hashed_password: Mapped[str]
    is_active: Mapped[bool] = mapped_column(default=True)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())

    posts: Mapped[list["Post"]] = relationship(back_populates="author", cascade="all, delete-orphan")


class Post(Base):
    __tablename__ = "posts"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(100))
    content: Mapped[str] = mapped_column(Text)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), index=True)
    date_posted: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=lambda: datetime.now(UTC))

    author: Mapped["User"] = relationship(back_populates="posts")
```

Key points:
- `Mapped[int]` gives the Python type; `Mapped[str | None]` makes a column **nullable**.
- `default=` is computed by **Python** when inserting; `server_default=` is computed by the **database** (works for inserts done outside your app too).
- Always **index foreign keys** you filter or join on (`user_id`).
- `cascade="all, delete-orphan"` deletes a user's posts when the user is deleted through the ORM; `ondelete="CASCADE"` does it at the database level.

### CRUD in 2.0 style

```python
from sqlalchemy import select, func

# Create
post = Post(title="Hi", content="...", user_id=1)
db.add(post)
db.commit()
db.refresh(post)                        # reload DB-generated values (id, defaults)

# Read one by primary key
post = db.get(Post, post_id)            # None if not found

# Read with filters
stmt = select(Post).where(Post.user_id == user_id).order_by(Post.date_posted.desc())
posts = db.scalars(stmt).all()          # list[Post]

first = db.scalars(select(User).where(User.email == email)).first()
exactly_one = db.scalars(select(User).where(User.id == 1)).one()   # raises if 0 or >1

# Count
total = db.scalar(select(func.count()).select_from(Post))

# Update
post.title = "New title"
db.commit()

# Delete
db.delete(post)
db.commit()
```

Old 1.x style `db.query(Post).filter(...)` still works but is legacy. Use `select()` in new code.

### Endpoint example

```python
SessionDep = Annotated[Session, Depends(get_db)]

@app.post("/posts", response_model=PostOut, status_code=201)
def create_post(data: PostCreate, db: SessionDep, user: CurrentUser):
    post = Post(**data.model_dump(), user_id=user.id)
    db.add(post)
    db.commit()
    db.refresh(post)
    return post                         # ORM object → PostOut via from_attributes
```

---

## 6.3 Session lifecycle and object states

| State | Meaning |
|---|---|
| **Transient** | Created with `Post(...)`, not added to a session |
| **Pending** | `db.add(post)`; will be INSERTed at the next flush |
| **Persistent** | In the session and in the DB (has an identity) |
| **Detached** | Was persistent, but its session closed |
| **Deleted** | `db.delete(post)` + flush |

- **flush** sends pending SQL to the database *inside the current transaction* (you get IDs back) but doesn't commit.
- **commit** flushes and commits the transaction.
- **rollback** undoes everything since the transaction began.
- **`expire_on_commit=True`** (the default) marks all objects stale after commit, so accessing `post.title` afterwards triggers a fresh SELECT. In async code that implicit query breaks, so **async sessions should use `expire_on_commit=False`**.

### Transactions

Group operations that must succeed or fail together:

```python
def transfer(db: Session, from_id: int, to_id: int, amount: Decimal):
    with db.begin():                         # commits on success, rolls back on exception
        a = db.get(Account, from_id, with_for_update=True)   # row lock
        b = db.get(Account, to_id, with_for_update=True)
        if a.balance < amount:
            raise HTTPException(400, "Insufficient funds")
        a.balance -= amount
        b.balance += amount
```

`with_for_update=True` issues `SELECT ... FOR UPDATE`, locking the rows so two simultaneous transfers can't both read the old balance (a **race condition**).

### Uniqueness: let the database decide

Checking "does this username exist?" and then inserting has a race: two requests can both pass the check. The real guarantee is a **unique constraint**; catch the error:

```python
from sqlalchemy.exc import IntegrityError

try:
    db.add(User(username=data.username, ...))
    db.commit()
except IntegrityError:
    db.rollback()
    raise HTTPException(409, "Username already taken")
```

Pre-checking is still nice for friendly messages; the constraint is the safety net.

---

## 6.4 Relationships and loading strategies

### One-to-many (User → Posts) shown above.

### Many-to-many (Posts ↔ Tags)

```python
from sqlalchemy import Table, Column

post_tags = Table(
    "post_tags", Base.metadata,
    Column("post_id", ForeignKey("posts.id", ondelete="CASCADE"), primary_key=True),
    Column("tag_id", ForeignKey("tags.id", ondelete="CASCADE"), primary_key=True),
)

class Tag(Base):
    __tablename__ = "tags"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(30), unique=True)
    posts: Mapped[list["Post"]] = relationship(secondary=post_tags, back_populates="tags")

# in Post:
tags: Mapped[list["Tag"]] = relationship(secondary=post_tags, back_populates="posts")
```

If the link needs extra columns (e.g. `added_at`), use an **association object** (a full model) instead of a plain table.

### The N+1 query problem

```python
posts = db.scalars(select(Post)).all()       # 1 query
for p in posts:
    print(p.author.username)                 # +1 query PER post (lazy load)
```

100 posts → **101 queries**. This often happens invisibly when a `response_model` includes `author`, because serialization touches `post.author` for every post.

Fix it with **eager loading**:

```python
from sqlalchemy.orm import selectinload, joinedload

# selectinload: 2 queries total. SELECT posts; SELECT users WHERE id IN (...)
posts = db.scalars(select(Post).options(selectinload(Post.author))).all()

# joinedload: 1 query with a JOIN. Good for many-to-one / one-to-one
posts = db.scalars(select(Post).options(joinedload(Post.author))).all()

# Nested
stmt = select(User).options(selectinload(User.posts).selectinload(Post.tags))
```

| Strategy | SQL | Best for |
|---|---|---|
| `lazy` (default) | Query on first access | Rarely-needed relationships |
| `selectinload` | Second query with `IN (...)` | **Collections** (one-to-many, many-to-many) |
| `joinedload` | `LEFT OUTER JOIN` in the same query | **Single objects** (many-to-one), small results |
| `raiseload` | Raises if accessed without eager load | Catching N+1 bugs in development |

To spot N+1: `create_engine(..., echo=True)` logs every SQL statement; watch for repeated identical queries.

---

## 6.5 Async setup

```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession

DATABASE_URL = "postgresql+asyncpg://user:pass@localhost/blog"
# or "postgresql+psycopg://..." (psycopg 3 supports async), or "sqlite+aiosqlite:///./blog.db"

engine = create_async_engine(DATABASE_URL, pool_size=10, pool_pre_ping=True)
AsyncSessionLocal = async_sessionmaker(engine, expire_on_commit=False)   # important for async

async def get_db():
    async with AsyncSessionLocal() as session:
        yield session

SessionDep = Annotated[AsyncSession, Depends(get_db)]

@app.get("/users/{user_id}/posts", response_model=list[PostOut])
async def user_posts(user_id: int, db: SessionDep):
    result = await db.scalars(
        select(Post)
        .where(Post.user_id == user_id)
        .options(selectinload(Post.author))      # required: no lazy loading in async
        .order_by(Post.date_posted.desc())
    )
    return result.all()

@app.post("/posts", response_model=PostOut, status_code=201)
async def create_post(data: PostCreate, db: SessionDep, user: CurrentUser):
    post = Post(**data.model_dump(), user_id=user.id)
    db.add(post)                  # add is NOT awaited
    await db.commit()
    await db.refresh(post, ["author"])   # load the relationship for the response
    return post

# Create tables at startup (dev only; use Alembic in real projects)
async with engine.begin() as conn:
    await conn.run_sync(Base.metadata.create_all)
```

Async rules to remember:
- `await` every call that talks to the DB: `execute`, `scalars`, `scalar`, `get`, `commit`, `refresh`, `delete`, `flush`. (`add` is not awaited: it only registers the object.)
- **No lazy loading.** Eager-load everything the response needs, or you get `MissingGreenlet`.
- `expire_on_commit=False`.
- One `AsyncSession` per task; don't share it across `asyncio.gather`.
- Dispose the engine on shutdown: `await engine.dispose()` in the lifespan.

---

## 6.6 Migrations with Alembic

`Base.metadata.create_all()` only creates **missing tables**. It never alters existing ones (adding a column, changing a type). Real projects use **Alembic**, which keeps a versioned history of schema changes, like git for your database schema.

```bash
pip install alembic
alembic init migrations                      # creates alembic.ini and migrations/
```

In `migrations/env.py`, point Alembic at your models and URL:

```python
from app.database import Base
from app import models            # import so all models register on Base.metadata
from app.config import get_settings

config.set_main_option("sqlalchemy.url", get_settings().database_url)
target_metadata = Base.metadata
```

Workflow:

```bash
alembic revision --autogenerate -m "add is_active to users"   # compares models vs DB
# → review the generated file in migrations/versions/! Autogenerate can miss things
alembic upgrade head              # apply all pending migrations
alembic downgrade -1              # undo the last one
alembic history                   # list migrations
alembic current                   # what version the DB is at
```

What autogenerate **can't detect** reliably: table/column **renames** (seen as drop + add, which loses data), some constraint and type changes, server defaults in some cases. Always review migrations.

**Production practices:**
- Run `alembic upgrade head` as a **deploy step** (or a container init step), not inside app startup with multiple workers (they'd race).
- Make migrations **backwards compatible** for zero-downtime deploys: add a nullable column → deploy code that writes it → backfill → then make it non-null in a later migration. Never rename/drop a column the running old code still uses.
- Large tables: create indexes `CONCURRENTLY` (Postgres) to avoid locking writes.

---

## 6.7 SQLModel

**SQLModel** (by FastAPI's author) combines SQLAlchemy and Pydantic: one class can be both a table and a schema.

```python
from sqlmodel import SQLModel, Field, Session, select

class HeroBase(SQLModel):
    name: str = Field(index=True)
    age: int | None = None

class Hero(HeroBase, table=True):            # table=True → a database table
    id: int | None = Field(default=None, primary_key=True)
    secret_name: str

class HeroPublic(HeroBase):                  # plain schema for responses
    id: int

class HeroCreate(HeroBase):
    secret_name: str
```

Pros: less duplication, great for simple CRUD. Cons: advanced SQLAlchemy features can be awkward, and you still want separate input/output models. Many teams use plain SQLAlchemy + Pydantic for complex apps.

---

## 6.8 Pagination

### Offset pagination

```python
@app.get("/posts", response_model=Page[PostOut])
def list_posts(db: SessionDep, page: int = Query(1, ge=1), size: int = Query(20, ge=1, le=100)):
    total = db.scalar(select(func.count()).select_from(Post))
    items = db.scalars(
        select(Post).order_by(Post.id.desc()).offset((page - 1) * size).limit(size)
    ).all()
    return {"items": items, "total": total, "page": page, "size": size}
```

Simple and allows jumping to page N, but `OFFSET 100000` makes the DB scan and discard 100,000 rows, and results shift if rows are inserted while paging.

### Cursor (keyset) pagination

```python
@app.get("/feed")
def feed(db: SessionDep, before_id: int | None = None, size: int = 20):
    stmt = select(Post).order_by(Post.id.desc()).limit(size + 1)
    if before_id:
        stmt = stmt.where(Post.id < before_id)
    rows = db.scalars(stmt).all()
    has_more = len(rows) > size
    items = rows[:size]
    return {"items": items, "next_cursor": items[-1].id if has_more else None}
```

Fast at any depth (uses the index), stable when new rows arrive; but no "jump to page 50". Used for infinite scroll and feeds. (For ordering by non-unique columns, use a compound cursor like `(date_posted, id)`.)

---

## 6.9 Performance checklist

- **Indexes** on columns used in `WHERE`, `JOIN`, `ORDER BY` (foreign keys especially). Check with `EXPLAIN ANALYZE`.
- **Eager-load** relationships returned by the API (avoid N+1).
- Select only needed columns for heavy lists: `select(Post.id, Post.title)`.
- **Bulk operations** for many rows: `db.execute(insert(Post), [dict1, dict2, ...])`.
- Size the **connection pool**: total connections = workers × (pool_size + max_overflow) must stay under the DB's `max_connections`. Use **PgBouncer** when you have many workers or serverless.
- Keep transactions **short**; never hold one open while calling an external API.
- **Cache** hot, rarely-changing reads (Redis), with a clear invalidation strategy.
- Use **read replicas** for heavy read traffic (route reads and writes to different engines).

---

## Interview questions for this chapter

**Q: Why keep SQLAlchemy models and Pydantic schemas separate?**
They solve different problems: models describe storage, schemas describe the API contract. Separation prevents leaking internal fields (passwords), allows different input/output shapes, and lets the database evolve without breaking clients.

**Q: How do you manage DB sessions in FastAPI?**
One engine per app (connection pool), one session per request via a `yield` dependency that closes it in `finally`. Commit explicitly (or in the dependency), roll back on errors.

**Q: What is the N+1 problem and how do you fix it?**
Loading N rows and then lazily loading a relationship for each causes N extra queries. Fix with eager loading: `selectinload` for collections, `joinedload` for single related objects. Detect with SQL logging (`echo=True`) or `raiseload`.

**Q: `selectinload` vs `joinedload`?**
`selectinload` runs a second query with `WHERE id IN (...)`; best for one-to-many/many-to-many, no row duplication. `joinedload` uses a JOIN in the same query; best for many-to-one/one-to-one; with collections it multiplies rows.

**Q: Why do you need Alembic if `create_all` exists?**
`create_all` only creates missing tables. It doesn't alter existing ones or track history. Alembic generates versioned, reviewable, reversible migrations and applies them consistently across environments.

**Q: How do you avoid race conditions on unique fields?**
Rely on a database unique constraint and handle `IntegrityError` (return 409). Application-level "check then insert" alone can race.

**Q: What does `expire_on_commit` do and why set it to False with async?**
By default, committed objects are expired and reloaded on next access, which triggers implicit queries. In async SQLAlchemy implicit I/O isn't allowed (MissingGreenlet), so `expire_on_commit=False` keeps the loaded values usable after commit.

**Q: Offset vs cursor pagination?**
Offset: simple, random page access, but slow for deep pages and unstable when data changes. Cursor/keyset: uses an indexed "last seen" value, fast at any depth and stable; no jumping to arbitrary pages. Use cursors for feeds and infinite scroll.

**Q: How do you handle a transaction spanning several operations?**
Use one session and `with db.begin():` (or commit once at the end, rolling back on exception). Use `SELECT ... FOR UPDATE` (`with_for_update=True`) when concurrent requests may modify the same rows.

**Q: How many DB connections will your app open?**
Roughly workers × (pool_size + max_overflow) per instance, times the number of instances. It must stay below the database's connection limit; use PgBouncer when that becomes tight.

**Q: How do you deploy schema changes without downtime?**
Backwards-compatible, multi-step migrations: add new nullable columns first, deploy code that writes both, backfill, then enforce constraints and remove old columns in later releases. Run migrations as a separate deploy step before the new code starts.
