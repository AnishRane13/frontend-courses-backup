# 5. Async and Concurrency

"When should I use `async def`?" is the most common FastAPI interview question, and the most commonly answered wrong. The wrong answer is "always, because it's faster". The right answer requires understanding the event loop and the thread pool.

---

## 5.1 Concurrency vs parallelism

- **Concurrency**: making progress on many tasks by switching between them. One cook preparing three dishes, stirring one while another boils.
- **Parallelism**: doing many tasks at literally the same time. Three cooks.

Web servers spend most of their time **waiting**: for the database, for another API, for the disk. Concurrency is what helps with waiting. Parallelism helps with heavy computation.

| Work type | Examples | What helps |
|---|---|---|
| **I/O-bound** | DB queries, HTTP calls, file reads, Redis | Concurrency (async or threads) |
| **CPU-bound** | Image processing, ML inference, big JSON/CSV crunching, password hashing | Parallelism (multiple processes) |

### The GIL

CPython's **Global Interpreter Lock** lets only one thread execute Python bytecode at a time. So:
- Threads **do** help I/O-bound work: a thread waiting on a socket releases the GIL.
- Threads **don't** speed up CPU-bound pure-Python work. For that, use multiple **processes** (several Uvicorn workers, `ProcessPoolExecutor`, Celery workers).

(Free-threaded builds of CPython without the GIL exist from 3.13 as an experimental option, but standard deployments still have it.)

---

## 5.2 The event loop

`asyncio` runs an **event loop**: a single thread that runs many **coroutines**, switching between them whenever one says "I'm waiting" with `await`.

```python
async def handler():
    user = await db.fetch_user(1)        # ← pauses here; the loop runs other requests meanwhile
    posts = await db.fetch_posts(user)   # ← and here
    return posts
```

The key rule: **switching only happens at `await`.** It's *cooperative* multitasking. If a coroutine does something slow *without* `await`, such as `time.sleep(2)`, `requests.get(...)`, a sync DB driver call or a heavy loop, **the whole event loop freezes** and every other request on that worker waits.

```
Event loop (one thread)
time ─────────────────────────────────────────────────────►
 req A: [run]─await DB──────────────[run]─done
 req B:      [run]─await API───[run]─done
 req C:           [run]─await DB─────────[run]─done
                  ↑ while A, B, C wait, the loop serves others

 With a blocking call in req A:
 req A: [run]─time.sleep(2)████████████████─done
 req B:                                     [run]... ← stuck 2 seconds
 req C:                                     [run]... ← stuck 2 seconds
```

---

## 5.3 How FastAPI runs `def` vs `async def`

This is the core of the chapter:

| You write | FastAPI runs it… | Safe to call blocking code? |
|---|---|---|
| `async def endpoint()` | **Directly on the event loop** | ❌ **No.** Blocks every request on the worker |
| `def endpoint()` | In a **thread pool** (via `anyio.to_thread.run_sync`) | ✅ Yes. Only that thread waits |

The thread pool has a default limit of **40 threads** per process (AnyIO's default capacity limiter). So with `def` endpoints, about 40 requests per worker can be waiting on blocking I/O at the same time; the rest queue.

The same applies to **dependencies**.

### The decision rule

```
Does the function call anything that supports `await`
(async DB driver, httpx.AsyncClient, aioredis…)?
 ├── Yes → use `async def` and `await` those calls.
 └── No, it uses blocking libraries (requests, psycopg2, sync SQLAlchemy, boto3, open())
       → use plain `def`. FastAPI puts it in the thread pool.

Not sure? → `def` is the safe default.
```

The worst case is the mix: **`async def` + blocking library**. It's slower than plain `def`, because it blocks the loop.

```python
import time, requests, httpx, asyncio

# ❌ BAD: blocks the event loop for 2s; all other requests freeze
@app.get("/bad")
async def bad():
    time.sleep(2)
    r = requests.get("https://api.example.com")     # blocking HTTP client
    return r.json()

# ✅ GOOD: sync function, runs in a thread
@app.get("/ok-sync")
def ok_sync():
    time.sleep(2)
    r = requests.get("https://api.example.com")
    return r.json()

# ✅ BEST for I/O-heavy work: real async all the way down
@app.get("/good-async")
async def good_async():
    await asyncio.sleep(2)
    async with httpx.AsyncClient() as client:
        r = await client.get("https://api.example.com")
    return r.json()
```

---

## 5.4 Calling blocking code from async code

Sometimes you're in `async def` and must call a blocking library (no async version exists):

```python
from fastapi.concurrency import run_in_threadpool   # re-export from Starlette

@app.get("/report")
async def report():
    data = await fetch_async_data()                  # async part
    pdf = await run_in_threadpool(render_pdf, data)  # blocking part → thread pool
    return Response(pdf, media_type="application/pdf")
```

Or with the standard library: `await asyncio.to_thread(render_pdf, data)`.

### CPU-heavy work

The thread pool doesn't help CPU-bound Python (GIL). Options:
- **Process pool**: `loop.run_in_executor(process_pool, heavy_fn, arg)`.
- **Task queue** (Celery, ARQ, RQ, Dramatiq): return `202 Accepted` with a job ID; the client polls or gets a webhook/WebSocket update. The standard answer for anything taking more than a second or two.
- **Native libraries** that release the GIL (NumPy, many image/ML libs) can benefit from threads.

---

## 5.5 Running things concurrently inside one request

Async shines when one request needs several independent I/O operations:

```python
import asyncio, httpx

@app.get("/dashboard/{user_id}")
async def dashboard(user_id: int):
    async with httpx.AsyncClient(timeout=5) as client:
        profile, orders, recs = await asyncio.gather(
            client.get(f"{USERS}/users/{user_id}"),
            client.get(f"{ORDERS}/orders?user={user_id}"),
            client.get(f"{RECS}/recommendations/{user_id}"),
        )
    return {"profile": profile.json(), "orders": orders.json(), "recs": recs.json()}
```

Sequentially: 200 + 300 + 250 = **750 ms**. With `gather`: about **300 ms** (the slowest call).

Python 3.11+ also has `asyncio.TaskGroup`, which cancels the remaining tasks if one fails:

```python
async with asyncio.TaskGroup() as tg:
    t1 = tg.create_task(get_profile(user_id))
    t2 = tg.create_task(get_orders(user_id))
profile, orders = t1.result(), t2.result()
```

> **Careful:** one SQLAlchemy `AsyncSession` must **not** be used by several concurrent tasks at once. To run DB queries in parallel, give each task its own session.

### Timeouts

Never wait forever on an external service:

```python
try:
    async with asyncio.timeout(3):            # Python 3.11+
        data = await slow_service()
except TimeoutError:
    raise HTTPException(504, "Upstream timed out")
```

And always set client timeouts: `httpx.AsyncClient(timeout=10)`.

---

## 5.6 Reusing clients and connection pools

Creating an HTTP client or DB engine per request is expensive (new TCP + TLS handshake each time). Create them **once** at startup and reuse them:

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.http = httpx.AsyncClient(timeout=10)   # one connection pool for the app
    yield
    await app.state.http.aclose()

app = FastAPI(lifespan=lifespan)

@app.get("/weather")
async def weather(request: Request):
    r = await request.app.state.http.get("https://api.weather.example/today")
    return r.json()
```

Database engines already hold a connection pool: create the engine once at module level or in the lifespan.

---

## 5.7 Sync vs async database access

| | Sync SQLAlchemy (`psycopg`/`psycopg2`) + `def` endpoints | Async SQLAlchemy (`asyncpg` / `psycopg` async) + `async def` |
|---|---|---|
| Simplicity | ✅ Simpler, lazy loading works | More rules (no lazy loading, `await` everything) |
| Concurrency | Limited by thread pool (~40/worker) + DB pool | Thousands of waiting requests per worker |
| Good for | Most CRUD apps, moderate traffic | High concurrency, many slow external calls, WebSockets |
| Libraries | Huge ecosystem | Need async-compatible libs throughout |

Honest interview answer: **sync is fine for most apps.** The database is usually the bottleneck, not the framework. Choose async when you have many concurrent, I/O-heavy requests, or when the whole stack is already async.

---

## 5.8 Async gotchas checklist

- `async def` endpoint calling `requests`, `time.sleep`, sync DB drivers, `boto3`, or heavy CPU work → **blocks the loop**.
- Forgot `await` → you get a coroutine object instead of the result (and a "coroutine was never awaited" warning).
- Creating `httpx.AsyncClient()` per request → no connection reuse; slow.
- Sharing one `AsyncSession` across `asyncio.gather` tasks → errors.
- Lazy-loading a relationship in async SQLAlchemy (`post.author` without eager loading) → `MissingGreenlet` error.
- Fire-and-forget `asyncio.create_task(...)` without keeping a reference → the task may be garbage-collected; errors get lost. Use `BackgroundTasks` or a task queue.
- CPU-heavy code in `def` → still limited by the GIL; use processes or a queue.

### Detecting a blocked loop

- Symptom: latency of *all* endpoints spikes when one slow endpoint is hit.
- Run with asyncio debug mode (`PYTHONASYNCIODEBUG=1`): it logs callbacks that take longer than 100 ms.
- Profilers like `py-spy` show where the event loop thread is stuck.

---

## Interview questions for this chapter

**Q: When should you use `async def` vs `def` in FastAPI?**
`async def` when everything slow inside it is awaitable (async DB driver, `httpx.AsyncClient`, etc.). `def` when it uses blocking libraries: FastAPI runs `def` endpoints in a thread pool so they don't block the event loop. Never call blocking code inside `async def`. When unsure, `def` is safe.

**Q: What happens if you call `time.sleep(5)` in an `async def` endpoint?**
It blocks the event loop thread for 5 seconds, so every other request handled by that worker process stalls too. Use `await asyncio.sleep(5)`, or make the endpoint `def`.

**Q: How does FastAPI run sync endpoints?**
In a thread pool (via AnyIO's `to_thread.run_sync`), default capacity 40 threads per process, so blocking calls only block their own thread.

**Q: Is async always faster?**
No. Async improves throughput for I/O-bound work with many concurrent requests. It doesn't speed up a single request's own work, doesn't help CPU-bound code, and done wrong (blocking calls in `async def`) it's slower than sync.

**Q: How would you call three external APIs in one endpoint efficiently?**
`async def` with a shared `httpx.AsyncClient` and `asyncio.gather` (or a `TaskGroup`), with timeouts. Total time becomes roughly the slowest call instead of the sum.

**Q: How do you handle a CPU-heavy task like generating a large report?**
Don't do it in the request: push it to a task queue (Celery/ARQ/RQ), return 202 with a job ID, and let the client poll or be notified. For short CPU work, a process pool. Threads won't help pure-Python CPU work because of the GIL.

**Q: What is the GIL and how does it affect FastAPI?**
CPython's lock allowing one thread to run Python bytecode at a time. I/O releases it, so threads and async work well for I/O-bound APIs; CPU-bound work needs multiple processes, which is why production runs several worker processes.

**Q: How do you call a blocking library from an `async def` endpoint?**
`await run_in_threadpool(func, *args)` (from `fastapi.concurrency`) or `await asyncio.to_thread(func, *args)`.

**Q: Why reuse an HTTP client instead of creating one per request?**
A client holds a connection pool; reusing it avoids a new TCP + TLS handshake per call and limits open connections. Create it in the lifespan and close it on shutdown.

**Q: What's `MissingGreenlet` in async SQLAlchemy?**
It happens when code triggers implicit I/O (typically lazy-loading a relationship) outside an `await` context. Fix with eager loading (`selectinload`/`joinedload`), `await session.refresh(obj, ["rel"])`, or `AsyncAttrs` with `await obj.awaitable_attrs.rel`.
