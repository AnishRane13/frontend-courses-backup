# 7. Security and Authentication

Security questions separate junior from mid-level developers. You need to explain the concepts (hashing, tokens, sessions, CORS, CSRF) and implement them correctly in FastAPI.

---

## 7.1 Vocabulary

| Term | Meaning |
|---|---|
| **Authentication (authn)** | *Who are you?* Verifying identity (password, token, OAuth login) |
| **Authorization (authz)** | *What may you do?* Roles, permissions, ownership checks |
| **Hashing** | One-way transformation; can't be reversed. Used for **passwords** |
| **Encryption** | Two-way with a key; can be reversed. Used for data you need back |
| **Signing** | Proves data wasn't modified and who created it (JWT signatures) |
| **Bearer token** | "Whoever holds this token is allowed": sent as `Authorization: Bearer <token>` |

---

## 7.2 Password hashing

**Never store passwords**, not even encrypted. Store a **slow, salted hash**:

- **Salt**: random data added per password, so identical passwords produce different hashes and precomputed "rainbow tables" are useless.
- **Slow on purpose**: algorithms like **Argon2** (recommended), **bcrypt**, **scrypt** are designed to be expensive, so brute-forcing leaked hashes takes years. General-purpose hashes like **SHA-256 or MD5 are wrong** for passwords: they're built to be fast.

```python
# pip install "pwdlib[argon2]"     (FastAPI's docs now use pwdlib; passlib is unmaintained)
from pwdlib import PasswordHash

password_hash = PasswordHash.recommended()       # Argon2

def hash_password(password: str) -> str:
    return password_hash.hash(password)          # salt is generated and embedded in the result

def verify_password(plain: str, hashed: str) -> bool:
    return password_hash.verify(plain, hashed)
```

A hash looks like `$argon2id$v=19$m=65536,t=3,p=4$<salt>$<hash>`: the algorithm, its cost parameters and the salt are all stored in the string, which is why `verify` needs nothing else.

Note that hashing is CPU-heavy by design: in an `async def` endpoint run it with `run_in_threadpool`, or keep the login endpoint `def`.

---

## 7.3 Sessions vs tokens

| | Server-side sessions | Stateless tokens (JWT) |
|---|---|---|
| What the client holds | A random session ID (usually in a cookie) | A signed token containing the claims |
| Server storage | Session data in DB/Redis | None needed to verify |
| Revocation (logout, ban) | Easy: delete the session | Hard: token stays valid until it expires |
| Scaling | Needs shared store (Redis) across instances | Any instance can verify with the key |
| Size | Tiny ID | Larger; sent with every request |
| Typical use | Server-rendered web apps, same-site SPAs | APIs, mobile apps, microservices, SPAs |

Neither is universally better. A good interview answer names the trade-off: **JWTs are easy to scale but hard to revoke; sessions are easy to revoke but need shared state.** A common compromise is short-lived access JWTs plus a revocable refresh token stored server-side.

---

## 7.4 JWT (JSON Web Token)

A JWT is three base64url parts separated by dots:

```
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiI0MiIsImV4cCI6MTcwMDAwMDAwMH0 . SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
       header                            payload                                   signature
```

- **Header**: algorithm, e.g. `{"alg": "HS256", "typ": "JWT"}`.
- **Payload (claims)**: `sub` (subject, usually user ID), `exp` (expiry), `iat` (issued at), plus custom claims like `role` or `scopes`.
- **Signature**: `HMAC_SHA256(header + "." + payload, SECRET_KEY)`.

**The payload is encoded, not encrypted.** Anyone can decode and read it (try jwt.io). Never put secrets or personal data in it. The signature only guarantees it **wasn't modified**.

Algorithms:
- **HS256** (symmetric): one secret signs and verifies. Simple; for a single service.
- **RS256/ES256** (asymmetric): private key signs, public key verifies. Use when other services must verify tokens without being able to create them (microservices, third parties).

---

## 7.5 Full OAuth2 password flow + JWT in FastAPI

The "OAuth2 password flow" means: client sends username + password as a form to a token endpoint, receives an access token, then sends it as a Bearer token.

```python
# auth.py
from datetime import datetime, timedelta, UTC
from typing import Annotated

import jwt                                     # pip install pyjwt
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from pwdlib import PasswordHash

SECRET_KEY = settings.secret_key.get_secret_value()   # long random value from env
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

password_hash = PasswordHash.recommended()

# Tells FastAPI: tokens come from "Authorization: Bearer ...",
# and the docs' "Authorize" button should log in at /auth/token
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/token")


def create_access_token(user_id: int, expires: timedelta | None = None) -> str:
    now = datetime.now(UTC)
    payload = {
        "sub": str(user_id),                  # "sub" must be a string
        "iat": now,
        "exp": now + (expires or timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)),
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)


def get_current_user(token: Annotated[str, Depends(oauth2_scheme)], db: SessionDep) -> User:
    credentials_error = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])   # checks signature AND exp
        user_id = int(payload["sub"])
    except (jwt.InvalidTokenError, KeyError, ValueError):
        raise credentials_error

    user = db.get(User, user_id)
    if user is None or not user.is_active:
        raise credentials_error
    return user

CurrentUser = Annotated[User, Depends(get_current_user)]
```

```python
# routes
@router.post("/auth/token", response_model=Token)
def login(form: Annotated[OAuth2PasswordRequestForm, Depends()], db: SessionDep):
    user = db.scalars(select(User).where(User.username == form.username)).first()
    # Same error for "no such user" and "wrong password": don't reveal which usernames exist
    if not user or not password_hash.verify(form.password, user.hashed_password):
        raise HTTPException(401, "Incorrect username or password", headers={"WWW-Authenticate": "Bearer"})
    return {"access_token": create_access_token(user.id), "token_type": "bearer"}


@router.get("/users/me", response_model=UserPublic)
def me(user: CurrentUser):
    return user
```

Important details:
- `OAuth2PasswordRequestForm` reads **form fields** `username` and `password` (OAuth2 spec), not JSON. Requires `python-multipart`.
- `algorithms=[ALGORITHM]` must be an explicit list: it prevents the classic "alg: none" / algorithm-confusion attack.
- `jwt.decode` automatically rejects **expired** tokens (`ExpiredSignatureError`, a subclass of `InvalidTokenError`).
- Return the **same message** for unknown user and wrong password (prevents username enumeration).
- The `WWW-Authenticate: Bearer` header on 401s is required by the spec.
- In `/docs`, the **Authorize** button now works: log in once and Swagger sends the token with every request.

---

## 7.6 Refresh tokens

Short-lived access tokens limit damage if one leaks, but users shouldn't log in every 15 minutes. Solution:

| Token | Lifetime | Stored where (browser) | Used for |
|---|---|---|---|
| **Access token** | 5–30 minutes | Memory (JS variable) | Every API request |
| **Refresh token** | Days–weeks | `HttpOnly`, `Secure`, `SameSite` cookie | Only `POST /auth/refresh` to get a new access token |

Best practices:
- Store refresh tokens (or their hash / a `jti` ID) **server-side**, so you can **revoke** them (logout, password change, "log out all devices").
- **Rotate** on every use: issue a new refresh token and invalidate the old one. If an old one is used again, that signals theft: revoke the whole family.
- Logout = delete the refresh token server-side + clear the cookie. The access token dies on its own shortly.
- For immediate access-token revocation, keep a deny-list of `jti`s in Redis until their `exp`.

---

## 7.7 Where should a browser app keep tokens?

| Storage | XSS can steal it? | CSRF risk? | Notes |
|---|---|---|---|
| `localStorage` / `sessionStorage` | ✅ **Yes**: any injected script can read it | No | Simple, but one XSS bug = stolen tokens |
| Memory (JS variable) | Harder (gone on reload) | No | Pair with refresh cookie to survive reloads |
| `HttpOnly` cookie | ❌ No: JS can't read it | ✅ Yes, must mitigate | Browser sends it automatically |

The common recommendation for SPAs: **access token in memory + refresh token in an `HttpOnly; Secure; SameSite=Lax/Strict` cookie**.

Setting a secure cookie in FastAPI:

```python
response.set_cookie(
    key="refresh_token",
    value=token,
    httponly=True,          # JS can't read it (XSS protection)
    secure=True,            # HTTPS only
    samesite="strict",      # not sent on cross-site requests (CSRF protection)
    max_age=60 * 60 * 24 * 14,
    path="/auth",           # only sent to auth endpoints
)
```

Reading it: `refresh_token: Annotated[str | None, Cookie()] = None`.

---

## 7.8 Authorization: roles, scopes, ownership

### Roles

```python
def require_role(*roles: str):
    def checker(user: CurrentUser) -> User:
        if user.role not in roles:
            raise HTTPException(status.HTTP_403_FORBIDDEN, "Not enough permissions")
        return user
    return checker

AdminUser = Annotated[User, Depends(require_role("admin"))]

@router.delete("/users/{user_id}", status_code=204)
def delete_user(user_id: int, admin: AdminUser, db: SessionDep): ...
```

### Ownership (the most common real-world check)

```python
@router.patch("/posts/{post_id}", response_model=PostOut)
def update_post(post_id: int, data: PostUpdate, user: CurrentUser, db: SessionDep):
    post = db.get(Post, post_id)
    if not post:
        raise HTTPException(404, "Post not found")
    if post.user_id != user.id and user.role != "admin":
        raise HTTPException(403, "You can only edit your own posts")
    ...
```

Forgetting this check is called **IDOR** (Insecure Direct Object Reference), #1 in the OWASP API Top 10 ("Broken Object Level Authorization"): user A changes the ID in the URL and edits user B's data. Some APIs return **404 instead of 403** so they don't reveal that the resource exists.

### OAuth2 scopes

Fine-grained permissions inside the token (`"scopes": ["posts:read", "posts:write"]`), checked with `Security(get_current_user, scopes=[...])` and `SecurityScopes` (see chapter 4). Common for third-party API access.

---

## 7.9 Other auth schemes in `fastapi.security`

```python
from fastapi.security import APIKeyHeader, HTTPBasic, HTTPBasicCredentials, HTTPBearer
import secrets

# API key, for server-to-server / internal services
api_key_header = APIKeyHeader(name="X-API-Key")

def verify_api_key(key: Annotated[str, Depends(api_key_header)]):
    if not secrets.compare_digest(key, settings.api_key):   # constant-time compare
        raise HTTPException(401, "Invalid API key")

# HTTP Basic, e.g. protecting /docs on a staging server
basic = HTTPBasic()

def check_basic(creds: Annotated[HTTPBasicCredentials, Depends(basic)]):
    ok_user = secrets.compare_digest(creds.username.encode(), b"admin")
    ok_pass = secrets.compare_digest(creds.password.encode(), settings.docs_password.encode())
    if not (ok_user and ok_pass):
        raise HTTPException(401, headers={"WWW-Authenticate": "Basic"})

# Generic bearer (e.g. tokens from an external identity provider)
bearer = HTTPBearer()
```

`secrets.compare_digest` takes the same time whether the first or last character differs, preventing **timing attacks** that guess a key one character at a time.

### "Login with Google/GitHub" (OAuth2 / OpenID Connect)

That's the **authorization code flow** (with PKCE for SPAs/mobile): user is redirected to the provider, logs in there, comes back with a code, your backend exchanges it for tokens. Libraries: **Authlib**, or a managed identity provider (Auth0, Keycloak, Cognito, Clerk, Supabase Auth), with FastAPI only *verifying* their JWTs (fetching their public keys from the JWKS endpoint).

---

## 7.10 CORS

**CORS (Cross-Origin Resource Sharing)** is enforced by **browsers**. An **origin** is scheme + host + port: `http://localhost:3000` and `http://localhost:8000` are different origins. By default a page can't read responses from another origin. CORS headers from the **server** tell the browser which origins are allowed.

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173", "https://app.example.com"],   # exact origins
    allow_credentials=True,          # allow cookies / Authorization header
    allow_methods=["*"],
    allow_headers=["*"],
)
```

How it works:
- **Simple requests** (GET/POST with simple headers): the browser sends the request and checks `Access-Control-Allow-Origin` on the response.
- **Preflight**: for requests with JSON content type, custom headers like `Authorization`, or methods like PUT/DELETE, the browser first sends an **`OPTIONS`** request asking permission. The middleware answers it.

Key facts:
- `allow_origins=["*"]` **cannot be combined with `allow_credentials=True`**: the spec forbids wildcard origins with credentials. List exact origins.
- CORS is **not a security feature for your server**: tools like curl or Postman ignore it. It protects *users' browsers* from malicious sites reading your API with their cookies.
- "CORS error" in the browser console but the request works in Postman → it's CORS configuration, not your endpoint.
- Avoiding CORS entirely: serve frontend and API from the same origin (e.g. Nginx routes `/api` to FastAPI), or use the dev server proxy (Vite `server.proxy`).

---

## 7.11 CSRF

**Cross-Site Request Forgery**: a malicious site makes the user's browser send a request to your API, and the browser **automatically attaches your cookies**.

- Only matters when auth is in **cookies**. `Authorization: Bearer` headers aren't attached automatically, so header-token APIs are not CSRF-vulnerable.
- Defences: `SameSite=Lax` or `Strict` cookies (main modern defence), CSRF tokens (double-submit cookie pattern), checking the `Origin` header on state-changing requests, and never changing state with GET.

---

## 7.12 OWASP API security checklist

- **Broken object level authorization (IDOR)**: always check ownership.
- **Broken authentication**: hash passwords properly, short-lived tokens, rate-limit login.
- **Broken property level authorization**: use `response_model` to avoid exposing fields; separate input models so clients can't set `is_admin` (mass assignment).
- **Unrestricted resource consumption**: pagination limits (`le=100`), request size limits, rate limiting, timeouts.
- **Injection**: SQLAlchemy parameterises queries; never build SQL with f-strings. `text("... WHERE id = :id")` with bound params if you need raw SQL.
- **Security misconfiguration**: no `debug=True` in production, hide `/docs` if internal, strict CORS, security headers (HSTS, `X-Content-Type-Options`), HTTPS everywhere.
- **Secrets**: from environment/secret manager, never in git; rotate keys.
- **Logging**: never log passwords, tokens or full card numbers.

Mass assignment example:

```python
# ❌ client could send {"username": "x", "role": "admin"}
@app.post("/users")
def create(data: dict, db: SessionDep):
    db.add(User(**data))

# ✅ input model only contains fields clients may set
class UserCreate(BaseModel):
    username: str
    email: EmailStr
    password: str
```

---

## Interview questions for this chapter

**Q: How do you store passwords?**
Hash them with a slow, salted, password-specific algorithm (Argon2 or bcrypt) via a library like pwdlib. Never plain text, never reversible encryption, never fast hashes like SHA-256/MD5.

**Q: Explain how JWT authentication works in FastAPI.**
Login endpoint verifies credentials (OAuth2PasswordRequestForm), signs a JWT with `sub` and `exp` using a secret key, returns it. Client sends `Authorization: Bearer <token>`. A `get_current_user` dependency using `OAuth2PasswordBearer` extracts the token, verifies signature and expiry with `jwt.decode`, loads the user, and raises 401 on failure. Protected routes depend on it.

**Q: Is the JWT payload secure?**
It's signed, not encrypted: anyone can read it, but can't modify it without invalidating the signature. Don't put sensitive data in it.

**Q: How do you log out a user with JWTs?**
Access tokens can't be "deleted"; keep them short-lived. Revoke the server-side refresh token and clear its cookie. For immediate revocation, maintain a deny-list of token IDs (`jti`) in Redis until expiry, or use a per-user token version checked on each request.

**Q: Access token vs refresh token?**
Access: short-lived, sent with every request. Refresh: long-lived, used only to obtain new access tokens, stored in an HttpOnly cookie and server-side so it can be revoked and rotated.

**Q: Where should a SPA store tokens?**
Access token in memory, refresh token in an HttpOnly, Secure, SameSite cookie. localStorage is readable by any XSS-injected script.

**Q: What is CORS and how do you configure it in FastAPI?**
A browser mechanism controlling whether pages from one origin may read responses from another. Configure `CORSMiddleware` with explicit `allow_origins`, `allow_credentials` if cookies/auth headers are used (not compatible with `*`), and allowed methods/headers. Preflight OPTIONS requests are handled by the middleware.

**Q: What is CSRF and when do you need to worry about it?**
A malicious site triggering requests from the user's browser, which automatically includes cookies. Relevant when auth uses cookies; mitigated with SameSite cookies, CSRF tokens and Origin checks. Bearer-header APIs aren't affected.

**Q: Authentication vs authorization? How do you implement roles?**
Authn = identity, authz = permissions. Roles via a dependency (`require_role("admin")`) that wraps `get_current_user` and raises 403; ownership checks comparing `resource.user_id` to the current user; scopes via `Security`.

**Q: What's IDOR?**
Insecure Direct Object Reference: an endpoint loads a resource by ID from the URL without checking the caller is allowed to access it. Fix with ownership checks on every object access.

**Q: Why use `secrets.compare_digest`?**
Constant-time comparison prevents timing attacks where an attacker measures response time to guess a secret character by character.

**Q: HS256 vs RS256?**
HS256 uses one shared secret for signing and verifying. RS256 uses a private key to sign and a public key to verify, so other services can verify tokens without being able to forge them.
