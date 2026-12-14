# 2. Requests and Responses

This chapter covers how data gets **into** your endpoint (path, query, body, headers, cookies, forms, files) and how it gets **out** (response models, status codes, response classes).

The rule FastAPI uses to decide where a parameter comes from:

| Declared as… | FastAPI reads it from |
|---|---|
| A name that appears in the path, e.g. `{item_id}` | **Path** |
| A simple type (`int`, `str`, `bool`, `float`, `list[str]`…) not in the path | **Query string** |
| A Pydantic model | **Request body** (JSON) |
| `Annotated[..., Header()]`, `Cookie()`, `Form()`, `File()`, `Body()` | That location, explicitly |
| `Request`, `Response`, `BackgroundTasks`, `WebSocket` | Injected special objects |
| `Annotated[..., Depends(...)]` | A dependency |

---

## 2.1 Path parameters

```python
@app.get("/users/{user_id}/posts/{post_id}")
def get_user_post(user_id: int, post_id: int):
    return {"user_id": user_id, "post_id": post_id}
```

- They're always **required** (a URL can't be missing part of its path).
- Types are converted and validated: `/users/abc/posts/1` → 422.

### Validation with `Path`

```python
from typing import Annotated
from fastapi import Path

@app.get("/items/{item_id}")
def read_item(item_id: Annotated[int, Path(title="The item ID", ge=1, le=1_000_000)]):
    ...
```

Numeric constraints: `gt`, `ge`, `lt`, `le`. String constraints: `min_length`, `max_length`, `pattern` (regex).

### Enums: a fixed set of allowed values

```python
from enum import Enum

class ModelName(str, Enum):      # inherit from str so it serialises as a string
    alexnet = "alexnet"
    resnet = "resnet"

@app.get("/models/{model_name}")
def get_model(model_name: ModelName):
    if model_name is ModelName.alexnet:
        ...
```

Any other value returns 422, and `/docs` shows a dropdown of allowed values.

### Paths containing slashes

```python
@app.get("/files/{file_path:path}")   # ":path" lets the parameter contain "/"
def read_file(file_path: str): ...
```

---

## 2.2 Query parameters

Any simple-typed parameter that isn't in the path is a query parameter.

```python
@app.get("/items")
def list_items(skip: int = 0, limit: int = 10, q: str | None = None, in_stock: bool = False):
    ...
```

- `GET /items?skip=20&limit=5&q=phone&in_stock=true`
- **With a default → optional. Without a default → required.**
- `bool` accepts `true/false`, `1/0`, `yes/no`, `on/off` (case-insensitive).

### Validation with `Query`

```python
from fastapi import Query

@app.get("/search")
def search(
    q: Annotated[str, Query(min_length=3, max_length=50, pattern="^[a-zA-Z0-9 ]+$")],
    page: Annotated[int, Query(ge=1)] = 1,
):
    ...
```

### Lists: `?tag=a&tag=b`

```python
@app.get("/posts")
def posts(tag: Annotated[list[str] | None, Query()] = None):
    return {"tags": tag}        # GET /posts?tag=python&tag=fastapi → ["python", "fastapi"]
```

You **must** use `Query()` for lists; otherwise FastAPI would assume `list[str]` is a JSON body.

### Aliases and deprecation

```python
item_query: Annotated[str | None, Query(alias="item-query", deprecated=True)] = None
# The URL uses ?item-query=...; Python uses item_query (hyphens aren't valid identifiers)
```

### Query parameter models (FastAPI 0.115+)

Group related query parameters in a Pydantic model:

```python
from pydantic import BaseModel, Field
from typing import Literal

class FilterParams(BaseModel):
    model_config = {"extra": "forbid"}     # reject unknown query params with 422

    limit: int = Field(100, gt=0, le=100)
    offset: int = Field(0, ge=0)
    order_by: Literal["created_at", "updated_at"] = "created_at"
    tags: list[str] = []

@app.get("/items")
def read_items(filters: Annotated[FilterParams, Query()]):
    return filters
```

The same works for headers (`Header()`) and cookies (`Cookie()`).

---

## 2.3 Request body

Declare a Pydantic model as a parameter, and FastAPI reads the **JSON body**:

```python
from pydantic import BaseModel

class PostCreate(BaseModel):
    title: str
    content: str
    published: bool = True
    tags: list[str] = []

@app.post("/posts")
def create_post(post: PostCreate):
    return post
```

FastAPI will:
1. Read the body as JSON (invalid JSON → 422).
2. Validate it against `PostCreate` (missing `title` → 422 with the exact field).
3. Give you a `PostCreate` instance with editor autocompletion.
4. Put the JSON Schema of `PostCreate` into the docs.

### Body + path + query together

```python
@app.put("/posts/{post_id}")
def update_post(post_id: int, post: PostCreate, notify: bool = False):
    ...
```
FastAPI tells them apart by the rules in the table above.

### Multiple bodies and `Body`

```python
from fastapi import Body

@app.put("/items/{item_id}")
def update(item: Item, user: User, importance: Annotated[int, Body(gt=0)]):
    ...
# Expected body:
# {"item": {...}, "user": {...}, "importance": 5}
```

With a single model you can still force it to be wrapped in a key with `Body(embed=True)`:

```python
def update(item: Annotated[Item, Body(embed=True)]): ...
# Expected body: {"item": {...}}
```

### Partial updates (PATCH)

```python
class PostUpdate(BaseModel):
    title: str | None = None
    content: str | None = None
    published: bool | None = None

@app.patch("/posts/{post_id}")
def patch_post(post_id: int, changes: PostUpdate):
    stored = get_post_from_db(post_id)
    update_data = changes.model_dump(exclude_unset=True)   # ONLY fields the client sent
    for field, value in update_data.items():
        setattr(stored, field, value)
    save(stored)
    return stored
```

> **Why `exclude_unset`?** Without it, fields the client didn't send come through as `None` and overwrite real data. `exclude_unset=True` distinguishes "not sent" from "sent as null".

---

## 2.4 Headers and cookies

```python
from fastapi import Header, Cookie

@app.get("/me")
def me(
    user_agent: Annotated[str | None, Header()] = None,     # reads "User-Agent"
    x_request_id: Annotated[str | None, Header()] = None,   # reads "X-Request-Id"
    session_id: Annotated[str | None, Cookie()] = None,
):
    ...
```

- Header names are **case-insensitive**, and FastAPI converts underscores to hyphens automatically (`user_agent` → `User-Agent`). Disable with `Header(convert_underscores=False)`.
- Repeated headers: `x_token: Annotated[list[str] | None, Header()] = None`.

---

## 2.5 Forms and files

Requires `python-multipart` (included in `fastapi[standard]`).

### HTML form data

```python
from fastapi import Form

@app.post("/login")
def login(username: Annotated[str, Form()], password: Annotated[str, Form()]):
    ...
```

Form data is sent as `application/x-www-form-urlencoded` (or `multipart/form-data` when it includes files), **not JSON**. You can't mix `Form` and a JSON body model in one request; that's an HTTP limitation, not FastAPI's.

### File uploads

```python
from fastapi import File, UploadFile

@app.post("/upload")
async def upload(file: UploadFile):
    contents = await file.read()
    return {"filename": file.filename, "content_type": file.content_type, "size": len(contents)}

@app.post("/upload-many")
async def upload_many(files: list[UploadFile]):
    return [f.filename for f in files]

@app.post("/upload-with-data")
async def upload_with_data(file: UploadFile, title: Annotated[str, Form()]):
    ...
```

**`bytes` vs `UploadFile`:**

| | `file: bytes = File()` | `file: UploadFile` |
|---|---|---|
| Storage | Whole file in memory | **Spooled**: memory up to a limit, then a temp file on disk |
| Large files | ❌ Can exhaust memory | ✅ Safe |
| Metadata | None | `filename`, `content_type`, `headers`, `size` |
| API | Just bytes | `await read()`, `write()`, `seek()`, `close()`, `.file` (a real file object) |

**Security notes for uploads (asked in interviews):**
- Never trust `file.filename`: it can contain `../` path tricks. Generate your own name (e.g. a UUID).
- Never trust `content_type`: it's sent by the client. Check the actual content (e.g. open images with Pillow).
- Limit size (read in chunks and stop past a limit; also set a limit in your reverse proxy, e.g. Nginx `client_max_body_size`).
- Store files outside your code directory, or in object storage (S3), and serve them with proper headers.

```python
import uuid, shutil
from pathlib import Path

UPLOAD_DIR = Path("media/uploads")

@app.post("/avatar")
def upload_avatar(file: UploadFile):           # def: file I/O runs in the thread pool
    if file.content_type not in {"image/jpeg", "image/png"}:
        raise HTTPException(400, "Only JPEG and PNG allowed")
    ext = ".jpg" if file.content_type == "image/jpeg" else ".png"
    dest = UPLOAD_DIR / f"{uuid.uuid4().hex}{ext}"
    with dest.open("wb") as out:
        shutil.copyfileobj(file.file, out)       # streams; doesn't load it all in memory
    return {"path": str(dest)}
```

---

## 2.6 The `Request` object

When you need something FastAPI doesn't parse for you, take the raw Starlette `Request`:

```python
from fastapi import Request

@app.get("/debug")
async def debug(request: Request):
    return {
        "method": request.method,
        "url": str(request.url),
        "path": request.url.path,
        "client_ip": request.client.host if request.client else None,
        "headers": dict(request.headers),
        "query": dict(request.query_params),
        "cookies": request.cookies,
    }

@app.post("/webhook")
async def webhook(request: Request):
    raw = await request.body()       # raw bytes, e.g. to verify a signature (Stripe, GitHub)
    data = await request.json()
```

Note: if you read the body manually, FastAPI doesn't validate it or document it.

`request.state` is a place to attach per-request data (e.g. middleware sets `request.state.request_id`). `request.app.state` holds app-wide data.

---

## 2.7 Response models

`response_model` defines the **shape of the output**. This is one of the most important FastAPI features for security and API contracts.

```python
class UserIn(BaseModel):
    username: str
    email: str
    password: str

class UserOut(BaseModel):
    username: str
    email: str

@app.post("/users", response_model=UserOut)
def create_user(user: UserIn):
    save(user)
    return user          # contains password, but the response won't
```

What `response_model` does:
1. **Filters**: only fields in `UserOut` are returned. This is how you avoid leaking `password`, `hashed_password`, internal IDs, etc.
2. **Validates** your output: if you return data that doesn't fit, you get a server error, which is good: it catches bugs.
3. **Converts** objects: with `from_attributes=True`, ORM objects become JSON.
4. **Documents** the response schema in OpenAPI.

### Return type annotation instead of `response_model`

```python
@app.get("/users/{user_id}")
def get_user(user_id: int) -> UserOut:
    ...
```

This works the same and helps type checkers. If **both** are given, `response_model` wins. Use `response_model` when the function returns something of a different type (e.g. an ORM object or a dict) and you'd otherwise get type-checker complaints.

### Useful options

```python
@app.get(
    "/items/{item_id}",
    response_model=Item,
    response_model_exclude_unset=True,      # omit fields that were never set (defaults)
    response_model_exclude_none=True,       # omit fields that are None
    response_model_include={"name", "price"},
    response_model_exclude={"internal_note"},
)
```

Prefer separate models over `include`/`exclude`: they show correctly in the docs.

### Lists and unions

```python
@app.get("/items", response_model=list[Item])
@app.get("/animal", response_model=Cat | Dog)       # first matching type is used
@app.get("/stats", response_model=dict[str, float])
```

### The "multiple models" pattern

Real apps use several schemas per resource:

```python
class UserBase(BaseModel):          # shared fields
    username: str
    email: EmailStr

class UserCreate(UserBase):         # input: what the client sends to create
    password: str

class UserUpdate(BaseModel):        # input: all optional, for PATCH
    username: str | None = None
    email: EmailStr | None = None

class UserPublic(UserBase):         # output: what the client sees
    id: int
    created_at: datetime

class UserInDB(UserBase):           # internal: never returned directly
    id: int
    hashed_password: str
```

---

## 2.8 Status codes

```python
from fastapi import status

@app.post("/items", status_code=status.HTTP_201_CREATED)
def create(...): ...

@app.delete("/items/{item_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete(item_id: int) -> None:
    ...                       # return nothing for 204
```

Use the `status` constants rather than raw numbers; they're self-documenting. (Note: newer versions name 422 `HTTP_422_UNPROCESSABLE_CONTENT`; older code uses `HTTP_422_UNPROCESSABLE_ENTITY`.)

### Changing the status code at runtime

```python
from fastapi import Response

@app.put("/items/{item_id}")
def upsert(item_id: int, item: Item, response: Response):
    if item_id not in db:
        db[item_id] = item
        response.status_code = status.HTTP_201_CREATED   # created
    else:
        db[item_id] = item                               # updated: default 200
    return item
```

The same injected `response` can set headers and cookies:

```python
response.headers["X-Total-Count"] = "42"
response.set_cookie("session", value, httponly=True, secure=True, samesite="lax", max_age=3600)
response.delete_cookie("session")
```

---

## 2.9 Response classes

By default FastAPI returns `JSONResponse`. You can return other types:

```python
from fastapi.responses import (
    HTMLResponse, PlainTextResponse, RedirectResponse,
    FileResponse, StreamingResponse, JSONResponse, Response,
)

@app.get("/page", response_class=HTMLResponse)
def page():
    return "<h1>Hello</h1>"

@app.get("/old-path")
def old():
    return RedirectResponse("/new-path", status_code=status.HTTP_308_PERMANENT_REDIRECT)

@app.get("/report.pdf")
def report():
    return FileResponse("files/report.pdf", media_type="application/pdf", filename="report.pdf")

@app.get("/custom")
def custom():
    return JSONResponse(content={"ok": True}, status_code=202, headers={"X-Custom": "1"})

@app.get("/xml")
def xml():
    return Response(content="<note>hi</note>", media_type="application/xml")
```

**Important:** when you **return a `Response` object directly**, FastAPI skips `response_model` validation and serialization: it sends exactly what you built. You must make the content JSON-safe yourself (use `jsonable_encoder` for datetimes, models, etc.).

### `jsonable_encoder`

Converts Pydantic models, datetimes, UUIDs, Decimals, sets, etc. into JSON-compatible Python types (dicts, lists, strings, numbers):

```python
from fastapi.encoders import jsonable_encoder

data = jsonable_encoder(item)       # e.g. before storing in a JSON column or Redis
```

### Streaming

```python
import asyncio

async def number_stream():
    for i in range(10):
        yield f"data: {i}\n\n"       # Server-Sent Events format
        await asyncio.sleep(1)

@app.get("/stream")
def stream():
    return StreamingResponse(number_stream(), media_type="text/event-stream")
```

Used for large file downloads, CSV exports generated on the fly, and streaming LLM output token by token.

---

## 2.10 Documenting endpoints

```python
@app.post(
    "/items",
    response_model=Item,
    status_code=201,
    tags=["items"],                                   # groups endpoints in /docs
    summary="Create an item",
    description="Creates an item. Name must be unique.",
    response_description="The created item",
    responses={409: {"description": "Item already exists"}},   # extra documented responses
    deprecated=False,
    include_in_schema=True,                           # False hides it from the docs
    operation_id="create_item",                       # nicer names in generated clients
)
def create_item(item: Item):
    """
    The docstring also becomes the description (Markdown supported)
    if `description` isn't given.
    """
```

Add examples to models so `/docs` is pre-filled:

```python
class Item(BaseModel):
    name: str = Field(examples=["Laptop"])
    price: float = Field(examples=[999.99])

    model_config = {"json_schema_extra": {"examples": [{"name": "Laptop", "price": 999.99}]}}
```

---

## Interview questions for this chapter

**Q: How does FastAPI know whether a parameter is a path, query or body parameter?**
If its name is in the path template → path. If it's a Pydantic model → body. If it's a simple type → query. Explicit markers (`Query`, `Path`, `Body`, `Header`, `Cookie`, `Form`, `File`) override the defaults.

**Q: How do you make a query parameter optional? Required?**
Optional: give it a default (`q: str | None = None`). Required: no default. `str | None` without a default is required but may be explicitly null-ish; it's the default value that decides optionality.

**Q: What's the purpose of `response_model`?**
It defines and enforces the output schema: filters out fields not in the model (e.g. passwords), validates the output, converts ORM objects, and documents the response. It's a security boundary as well as a contract.

**Q: What happens if you return a `JSONResponse` directly?**
FastAPI sends it as-is: no `response_model` filtering or validation. You must serialise data yourself, e.g. with `jsonable_encoder`.

**Q: How do you implement PATCH correctly?**
A schema where every field is optional, then `model_dump(exclude_unset=True)` so only fields the client actually sent are applied. Otherwise unsent fields arrive as `None` and overwrite stored data.

**Q: `UploadFile` vs `bytes`?**
`bytes` loads the whole file into memory. `UploadFile` is spooled (memory up to a threshold, then disk), exposes a file-like object and metadata, and is the right choice for anything but tiny files.

**Q: Can you send JSON and form data in the same request?**
No. A request has one content type: JSON (`application/json`) or form (`application/x-www-form-urlencoded` / `multipart/form-data`). This is an HTTP rule. With files, send other data as form fields, or as a JSON string inside a form field.

**Q: How do you return a different status code depending on the outcome?**
Inject `response: Response` and set `response.status_code`, or return a `JSONResponse(status_code=...)`, or raise `HTTPException` for errors.

**Q: How do you read a header like `X-API-Key`?**
`x_api_key: Annotated[str | None, Header()] = None`. FastAPI maps underscores to hyphens and matches case-insensitively. For auth, prefer `fastapi.security.APIKeyHeader` so it appears in the docs' Authorize dialog.

**Q: Why use separate input and output models?**
Input and output differ: clients send a password but must never receive it; the server generates `id` and `created_at`; updates have all-optional fields. Separate models make each contract explicit, secure and accurately documented.
