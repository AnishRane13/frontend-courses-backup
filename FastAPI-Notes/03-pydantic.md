# 3. Pydantic v2

Pydantic is the **data layer** of FastAPI. Every request body, response model, query-parameter model and settings object is a Pydantic model. Knowing Pydantic well is half of knowing FastAPI.

Pydantic v2 (2023) rewrote the core in Rust (`pydantic-core`), making validation **5–50× faster** than v1, and renamed many methods. Interviewers sometimes ask about the migration, so the v1 → v2 table is at the end.

---

## 3.1 What Pydantic does

```python
from datetime import datetime
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str
    signup_ts: datetime | None = None
    tags: list[str] = []

user = User(id="42", name="Anish", signup_ts="2026-01-15T10:00:00", tags=("a", "b"))
print(user.id)          # 42           (str "42" → int 42)
print(user.signup_ts)   # datetime(2026, 1, 15, 10, 0)
print(user.tags)        # ['a', 'b']   (tuple → list)
```

Three jobs:
1. **Parsing / coercion**: converts input into the declared types where it's safe ("42" → 42).
2. **Validation**: rejects input that can't be converted or breaks constraints, with precise error messages.
3. **Serialization**: turns models back into dicts/JSON (`model_dump`, `model_dump_json`).

Plus it generates **JSON Schema**, which FastAPI uses for the docs.

### Validation errors

```python
from pydantic import ValidationError

try:
    User(id="abc", name=None)
except ValidationError as e:
    print(e.errors())
# [
#   {'type': 'int_parsing', 'loc': ('id',), 'msg': 'Input should be a valid integer, unable to parse string as an integer', 'input': 'abc'},
#   {'type': 'string_type', 'loc': ('name',), 'msg': 'Input should be a valid string', 'input': None}
# ]
```

FastAPI catches these for request data and returns them as the `detail` of a **422** response. Pydantic collects **all** errors, not just the first, which is great for forms in your frontend.

---

## 3.2 Strict vs lax mode

By default Pydantic is **lax**: it coerces sensible values (`"42"` → `42`, `"true"` → `True`, `1` → `True`). Strict mode disables coercion:

```python
from pydantic import BaseModel, ConfigDict, StrictInt, Field

class A(BaseModel):
    model_config = ConfigDict(strict=True)   # whole model strict
    count: int

class B(BaseModel):
    count: StrictInt                          # one field strict
    other: int = Field(strict=True)           # same thing with Field
```

Note: query and path parameters always arrive as **strings**, so they *need* lax mode to become ints.

---

## 3.3 Fields and constraints

```python
from pydantic import BaseModel, Field, EmailStr, HttpUrl, AnyUrl
from typing import Annotated, Literal
from decimal import Decimal
from uuid import UUID, uuid4

class Product(BaseModel):
    id: UUID = Field(default_factory=uuid4)                 # new value per instance
    name: str = Field(min_length=1, max_length=100)
    sku: str = Field(pattern=r"^[A-Z]{3}-\d{4}$")
    price: Decimal = Field(gt=0, max_digits=10, decimal_places=2)
    quantity: int = Field(default=0, ge=0)
    status: Literal["draft", "active", "archived"] = "draft"
    tags: list[str] = Field(default_factory=list, max_length=10)
    website: HttpUrl | None = None
    contact: EmailStr                                       # needs `email-validator`
    internal_note: str = Field(default="", exclude=True)    # never serialised
    display_name: str = Field(alias="displayName")          # input key differs from attribute
```

### Mutable defaults

```python
tags: list[str] = []        # Safe in Pydantic: the default is copied for each instance
```
Unlike plain Python functions/classes, Pydantic deep-copies mutable defaults, so instances don't share the same list. `default_factory` is still clearer and required for values like `uuid4()` or `datetime.now()` that must be computed per instance.

### Reusable constrained types with `Annotated`

```python
Username = Annotated[str, Field(min_length=3, max_length=30, pattern=r"^[a-z0-9_]+$")]
PositiveMoney = Annotated[Decimal, Field(gt=0, decimal_places=2)]

class Signup(BaseModel):
    username: Username

class Transfer(BaseModel):
    amount: PositiveMoney
```

### Optional vs nullable vs required

This trips people up:

| Declaration | Required? | Can be `None`? |
|---|---|---|
| `name: str` | ✅ | ❌ |
| `name: str \| None` | ✅ (must be sent, may be null) | ✅ |
| `name: str = "x"` | ❌ | ❌ |
| `name: str \| None = None` | ❌ | ✅ |

**Required-ness comes from the default, not from `| None`.** (This differs from Pydantic v1, where `Optional[str]` implied a default of `None`.)

---

## 3.4 Nested models

```python
class Address(BaseModel):
    street: str
    city: str
    country: str = "IN"

class Company(BaseModel):
    name: str
    address: Address
    employees: list["Employee"] = []     # forward reference as a string

class Employee(BaseModel):
    name: str
    manager: "Employee | None" = None    # self-reference

Company.model_rebuild()                  # resolve forward references if needed
```

Input like `{"name": "X", "address": {"street": "...", "city": "Pune"}}` is validated recursively, and errors point to the exact nested location: `loc: ("address", "city")`.

---

## 3.5 Validators

### Field validators

```python
from pydantic import BaseModel, field_validator

class Signup(BaseModel):
    username: str
    password: str

    @field_validator("username")
    @classmethod
    def no_spaces(cls, v: str) -> str:
        if " " in v:
            raise ValueError("must not contain spaces")
        return v.lower()                       # validators can also transform

    @field_validator("password")
    @classmethod
    def strong_password(cls, v: str) -> str:
        if len(v) < 8 or v.isalpha():
            raise ValueError("must be 8+ characters and include a number or symbol")
        return v
```

Modes:
- `mode="after"` (default): runs after Pydantic's own type validation; you get a typed value.
- `mode="before"`: runs on the raw input, before type conversion. Useful to normalise messy input (e.g. split a comma-separated string into a list).
- `mode="wrap"`: you control calling the inner validator.
- `mode="plain"`: replaces Pydantic's validation for that field entirely.

```python
@field_validator("tags", mode="before")
@classmethod
def split_csv(cls, v):
    if isinstance(v, str):
        return [t.strip() for t in v.split(",") if t.strip()]
    return v
```

### Model validators (cross-field rules)

```python
from pydantic import model_validator
from typing import Self

class PasswordChange(BaseModel):
    new_password: str
    confirm_password: str

    @model_validator(mode="after")
    def passwords_match(self) -> Self:
        if self.new_password != self.confirm_password:
            raise ValueError("passwords do not match")
        return self

class DateRange(BaseModel):
    start: date
    end: date

    @model_validator(mode="after")
    def check_order(self) -> Self:
        if self.end < self.start:
            raise ValueError("end must be after start")
        return self
```

### `Annotated` validators (reusable)

```python
from pydantic import AfterValidator

def not_blank(v: str) -> str:
    if not v.strip():
        raise ValueError("must not be blank")
    return v.strip()

NonBlankStr = Annotated[str, AfterValidator(not_blank)]

class Comment(BaseModel):
    body: NonBlankStr
```

> **Where should validation live?** Shape and format rules (types, lengths, regex, ranges, cross-field consistency) belong in Pydantic. Rules that need the database ("username already taken", "post exists") belong in the endpoint or service layer, because validators should be fast and side-effect free.

---

## 3.6 Computed fields and properties

```python
from pydantic import computed_field

class Rectangle(BaseModel):
    width: float
    height: float

    @computed_field
    @property
    def area(self) -> float:
        return self.width * self.height

Rectangle(width=2, height=3).model_dump()
# {'width': 2.0, 'height': 3.0, 'area': 6.0}
```

`@computed_field` values are included in serialization and in the response schema.

---

## 3.7 Serialization

```python
user.model_dump()                          # → dict (Python types: datetime stays datetime)
user.model_dump(mode="json")               # → dict with JSON-safe types (datetime → str)
user.model_dump_json()                     # → JSON string (fast, done in Rust)
user.model_dump(exclude_unset=True)        # only fields explicitly set (PATCH!)
user.model_dump(exclude_none=True)         # drop None values
user.model_dump(exclude_defaults=True)     # drop values equal to defaults
user.model_dump(include={"id", "name"})
user.model_dump(exclude={"password"})
user.model_dump(by_alias=True)             # use aliases as keys
```

### Custom serialization

```python
from pydantic import field_serializer

class Event(BaseModel):
    at: datetime
    price: Decimal

    @field_serializer("at")
    def iso_date(self, v: datetime) -> str:
        return v.strftime("%d %b %Y")

    @field_serializer("price")
    def money(self, v: Decimal) -> str:
        return f"{v:.2f}"
```

### Aliases: snake_case in Python, camelCase in JSON

Very common when the frontend is JavaScript:

```python
from pydantic import ConfigDict
from pydantic.alias_generators import to_camel

class CamelModel(BaseModel):
    model_config = ConfigDict(
        alias_generator=to_camel,        # first_name ↔ firstName
        populate_by_name=True,           # also accept first_name on input
    )

class UserOut(CamelModel):
    first_name: str
    last_name: str
```

FastAPI serialises responses **by alias** by default, so the frontend receives `{"firstName": ..., "lastName": ...}`.

---

## 3.8 Creating models from other objects

```python
# From a dict (validates)
user = User.model_validate({"id": 1, "name": "A"})

# From a JSON string (faster than json.loads + model_validate)
user = User.model_validate_json('{"id": 1, "name": "A"}')

# From an object with attributes, e.g. a SQLAlchemy model
class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)   # was orm_mode = True in v1
    id: int
    username: str

user_out = UserOut.model_validate(orm_user)

# Without validation (trusted data only; faster)
user = User.model_construct(id=1, name="A")

# Copy with changes
updated = user.model_copy(update={"name": "B"})
```

**`from_attributes=True`** is what lets FastAPI turn SQLAlchemy objects into responses: it reads `orm_user.id`, `orm_user.username` etc. as attributes instead of dict keys. It also reads `@property` values on the ORM model and **follows relationships** (`post.author.username`), which is how nested responses work.

---

## 3.9 Model configuration

```python
class Strict(BaseModel):
    model_config = ConfigDict(
        extra="forbid",              # unknown fields → error  ("ignore" default, "allow" keeps them)
        frozen=True,                 # immutable and hashable
        str_strip_whitespace=True,   # "  hi  " → "hi"
        str_min_length=1,
        validate_assignment=True,    # re-validate when you set an attribute
        from_attributes=True,
        populate_by_name=True,
        use_enum_values=True,        # store enum .value instead of the enum member
    )
```

`extra="forbid"` is worth using on input models: a typo like `{"titel": ...}` becomes a clear 422 instead of being silently ignored.

---

## 3.10 Generic models

Useful for consistent API envelopes, especially pagination:

```python
from typing import Generic, TypeVar
from pydantic import BaseModel

T = TypeVar("T")

class Page(BaseModel, Generic[T]):
    items: list[T]
    total: int
    page: int
    size: int

@app.get("/posts", response_model=Page[PostOut])
def list_posts(...):
    return Page(items=posts, total=total, page=page, size=size)
```

(Python 3.12+ also allows `class Page[T](BaseModel): ...`.)

---

## 3.11 Discriminated unions

When a field can be one of several shapes, a **discriminator** tells Pydantic which model to use, faster and with clearer errors than trying each:

```python
from typing import Literal, Annotated
from pydantic import Field

class CardPayment(BaseModel):
    method: Literal["card"]
    card_number: str

class UpiPayment(BaseModel):
    method: Literal["upi"]
    upi_id: str

Payment = Annotated[CardPayment | UpiPayment, Field(discriminator="method")]

class Order(BaseModel):
    payment: Payment
```

---

## 3.12 TypeAdapter: validation without a model

```python
from pydantic import TypeAdapter

ids = TypeAdapter(list[int]).validate_python(["1", "2", "3"])   # [1, 2, 3]
```

Handy for validating lists or simple types from external APIs.

---

## 3.13 Settings with `pydantic-settings`

Configuration from environment variables and `.env` files, validated like any model.

```bash
pip install pydantic-settings      # separate package in v2
```

```python
from functools import lru_cache
from pydantic import PostgresDsn, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8", extra="ignore")

    app_name: str = "Blog API"
    debug: bool = False
    database_url: PostgresDsn               # required → app fails at startup if missing
    secret_key: SecretStr                   # hidden in logs/repr
    access_token_expire_minutes: int = 30
    cors_origins: list[str] = ["http://localhost:3000"]   # env value as JSON: '["https://a.com"]'

@lru_cache                                  # read env/.env once, reuse everywhere
def get_settings() -> Settings:
    return Settings()

# In endpoints
@app.get("/info")
def info(settings: Annotated[Settings, Depends(get_settings)]):
    return {"app": settings.app_name}

# Secret values
settings.secret_key.get_secret_value()
```

Environment variable names are matched **case-insensitively** to field names (`DATABASE_URL` → `database_url`). Real environment variables override `.env` values.

Why use it: **fail fast** (missing config crashes at startup, not at 3 AM on the first request that needs it), type conversion, one documented place for all config, and easy overriding in tests via `app.dependency_overrides[get_settings]`.

---

## 3.14 Pydantic v1 → v2 cheat sheet

| v1 | v2 |
|---|---|
| `.dict()` | `.model_dump()` |
| `.json()` | `.model_dump_json()` |
| `.parse_obj(d)` | `.model_validate(d)` |
| `.parse_raw(s)` | `.model_validate_json(s)` |
| `.copy(update=...)` | `.model_copy(update=...)` |
| `.schema()` | `.model_json_schema()` |
| `.construct()` | `.model_construct()` |
| `class Config: orm_mode = True` | `model_config = ConfigDict(from_attributes=True)` |
| `@validator` | `@field_validator` |
| `@root_validator` | `@model_validator` |
| `Optional[X]` implies default `None` | `X \| None` is **required** unless you give a default |
| `BaseSettings` in `pydantic` | Separate `pydantic-settings` package |
| `regex=` | `pattern=` |
| `const=True` | `Literal[...]` |

---

## Interview questions for this chapter

**Q: What is Pydantic and how does FastAPI use it?**
A data validation and serialization library driven by type hints. FastAPI uses it to validate request bodies/parameters, to filter and serialize responses (`response_model`), to generate JSON Schema for the OpenAPI docs, and (via pydantic-settings) for configuration.

**Q: What changed in Pydantic v2?**
Core rewritten in Rust (much faster), methods renamed (`model_dump`, `model_validate`…), `ConfigDict` instead of inner `Config`, `field_validator`/`model_validator`, `from_attributes` replaces `orm_mode`, `X | None` no longer implies optional, settings moved to `pydantic-settings`, plus new features like `computed_field`, discriminated unions and `TypeAdapter`.

**Q: What does `from_attributes=True` do?**
Lets a model be built from an arbitrary object's attributes (e.g. a SQLAlchemy instance) instead of only from dicts. FastAPI relies on it to return ORM objects through a `response_model`, including nested relationships and properties.

**Q: `field_validator` vs `model_validator`?**
`field_validator` checks or transforms one field. `model_validator` sees the whole model, for cross-field rules (passwords match, end after start). `mode="before"` runs on raw input, `mode="after"` on validated values.

**Q: `exclude_unset` vs `exclude_none` vs `exclude_defaults`?**
`exclude_unset`: drop fields the caller didn't explicitly provide (key for PATCH). `exclude_none`: drop fields whose value is `None`. `exclude_defaults`: drop fields equal to their default, whether set explicitly or not.

**Q: Is `name: str | None` optional in Pydantic v2?**
No. It's required but may be `None`. It becomes optional only with a default: `name: str | None = None`.

**Q: How do you return camelCase JSON while keeping snake_case in Python?**
`alias_generator=to_camel` with `populate_by_name=True` in `model_config`. FastAPI serialises by alias.

**Q: Where should you validate "email already exists"?**
Not in a Pydantic validator: it needs the database. Do it in the endpoint/service layer (and back it with a unique constraint in the database, which is the real guarantee against race conditions).

**Q: How do you manage configuration and secrets?**
`pydantic-settings` `BaseSettings` reading environment variables/`.env`, cached with `@lru_cache`, injected with `Depends(get_settings)`, `SecretStr` for secrets, required fields so the app fails at startup if config is missing; secrets come from the environment or a secrets manager, never from git.

**Q: What's a discriminated union and why use it?**
A union where a literal field (the discriminator) says which model applies. Pydantic picks the right model directly instead of trying each, which is faster, unambiguous and produces clearer errors; it also documents well in OpenAPI.
