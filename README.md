# FastAPI Starter Template 🚀

Production-ready FastAPI template with authentication, database, tests, and deployment config.

## Features

- **FastAPI** with async support
- **SQLAlchemy 2.0** async ORM
- **JWT Authentication** with refresh tokens
- **Alembic** database migrations
- **pytest** with async test fixtures
- **Docker** + docker-compose
- **GitHub Actions** CI/CD
- **Pre-configured** logging, CORS, error handling

## Quick Start

```bash
# Clone
git clone https://github.com/Spinov001/fastapi-starter-template.git
cd fastapi-starter-template

# Install
pip install -r requirements.txt

# Run
uvicorn app.main:app --reload

# Test
pytest
```

## Project Structure

```
├── app/
│   ├── main.py              # FastAPI app entry point
│   ├── config.py            # Settings from environment
│   ├── database.py          # Async SQLAlchemy setup
│   ├── models/
│   │   ├── user.py          # User model
│   │   └── base.py          # Base model
│   ├── schemas/
│   │   ├── user.py          # Pydantic schemas
│   │   └── auth.py          # Auth schemas
│   ├── api/
│   │   ├── auth.py          # Login, register, refresh
│   │   ├── users.py         # CRUD endpoints
│   │   └── deps.py          # Dependencies (get_db, get_current_user)
│   ├── services/
│   │   ├── auth.py          # JWT logic
│   │   └── user.py          # User business logic
│   └── middleware/
│       ├── cors.py          # CORS config
│       └── logging.py       # Request logging
├── migrations/              # Alembic migrations
├── tests/
│   ├── conftest.py          # Test fixtures
│   ├── test_auth.py         # Auth tests
│   └── test_users.py        # User tests
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── .github/workflows/ci.yml
```

## Core Files

### app/main.py
```python
from fastapi import FastAPI
from contextlib import asynccontextmanager
from app.database import engine, Base
from app.api import auth, users
from app.middleware.cors import setup_cors
from app.middleware.logging import LoggingMiddleware

@asynccontextmanager
async def lifespan(app: FastAPI):
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield
    await engine.dispose()

app = FastAPI(title="API", version="1.0.0", lifespan=lifespan)
setup_cors(app)
app.add_middleware(LoggingMiddleware)
app.include_router(auth.router, prefix="/auth", tags=["auth"])
app.include_router(users.router, prefix="/users", tags=["users"])
```

### app/database.py
```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker, DeclarativeBase
from app.config import settings

engine = create_async_engine(settings.DATABASE_URL, echo=False)
async_session = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

class Base(DeclarativeBase):
    pass

async def get_db():
    async with async_session() as session:
        yield session
```

### app/api/auth.py
```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.ext.asyncio import AsyncSession
from app.database import get_db
from app.schemas.auth import LoginRequest, TokenResponse
from app.services.auth import authenticate_user, create_tokens

router = APIRouter()

@router.post("/login", response_model=TokenResponse)
async def login(data: LoginRequest, db: AsyncSession = Depends(get_db)):
    user = await authenticate_user(db, data.email, data.password)
    if not user:
        raise HTTPException(401, "Invalid credentials")
    return create_tokens(user.id)

@router.post("/register", response_model=TokenResponse)
async def register(data: LoginRequest, db: AsyncSession = Depends(get_db)):
    user = await create_user(db, data.email, data.password)
    return create_tokens(user.id)
```

## Environment Variables

```env
DATABASE_URL=postgresql+asyncpg://user:pass@localhost/dbname
SECRET_KEY=your-secret-key
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
```

## Docker

```bash
docker-compose up -d
```

## Testing

```bash
# Run all tests
pytest

# With coverage
pytest --cov=app --cov-report=html
```

## Related

- [API Testing Toolkit](https://github.com/Spinov001/api-testing-toolkit) — Test your API endpoints
- [GitHub Actions Templates](https://github.com/spinov001-art/github-actions-templates) — CI/CD workflows
- [Python Web Scraper Template](https://github.com/spinov001-art/python-web-scraper-template) — Scraper template
- [Python Telegram Bot Template](https://github.com/spinov001-art/python-telegram-bot-template) — Telegram bot
- [Awesome Free APIs 2026](https://github.com/spinov001-art/awesome-free-apis-2026) — 150+ free APIs

## Author

**Aleksej Spinov** — [GitHub](https://github.com/spinov001-art) | [Dev.to](https://dev.to/spinov001) | Spinov001@gmail.com

Star if useful!

---

## Need Custom Data Solution?

I build custom scrapers, data pipelines, and automation tools — delivered in **48 hours for $250 flat rate.**

**Reply by Friday for a priority slot** — email [spinov001@gmail.com](mailto:spinov001@gmail.com) or browse [88+ ready-made scrapers](https://apify.com/knotless_cadence)
