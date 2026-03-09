# Healthcare Booking Platform

A comprehensive multi-tenant healthcare booking system with individual clinic websites and centralized management.

## Architecture Overview

### Main Components:
1. **Main Booking Website** - Central hub for users to search and book appointments
2. **Individual Clinic Websites** - Unique websites for each clinic/hospital
3. **Admin Panels** - Management interfaces for clinics
4. **Super Admin Panel** - Centralized control and monitoring

### Key Features:
- **Unique Clinic IDs** - Each clinic has a unique identifier for direct access
- **Multi-tenant Architecture** - Isolated clinic websites with shared infrastructure
- **Role-based Access** - Different permissions for super admin, clinic admins, and users
- **Responsive Design** - Mobile-friendly interface
- **Real-time Booking** - Live appointment scheduling
- **Search & Filter** - Advanced search by location, specialty, doctor, or clinic ID

## Project Structure

```
PROJECT 2.0/
├── backend/                 # Python FastAPI backend
│   ├── app/
│   │   ├── api/v1/         # API endpoints
│   │   ├── core/           # Configuration and utilities
│   │   ├── models/         # SQLAlchemy models
│   │   └── services/       # Business logic
│   ├── main.py             # FastAPI application
│   └── requirements.txt    # Python dependencies
├── main-website/           # Central booking platform (React)
├── clinic-templates/       # Individual clinic websites (React)
├── admin-panels/          # Admin interfaces (React)
├── shared/                # Shared components and utilities
└── docs/                  # Documentation
```

## Technology Stack

- **Backend**: Python FastAPI with SQLAlchemy
- **Database**: MySQL (PyMySQL driver) with Alembic migrations or SQLAlchemy auto-create
- **Frontend**: React.js with TypeScript
- **Authentication**: JWT tokens
- **Styling**: Tailwind CSS
- **Deployment**: Docker containers

## Getting Started

1. Install dependencies: `npm run setup`
2. Set up environment variables: `cp env.example .env`
3. Start development server: `npm run dev`
4. Access main website at `http://localhost:3000`
5. Access API docs at `http://localhost:8000/api/docs`

## Clinic ID System

Each clinic receives a unique 6-character alphanumeric ID (e.g., `CLN001`, `HSP042`). Users can:
- Search by clinic ID directly
- Access clinic website via: `domain.com/clinic/[ID]`
- Book appointments through the main platform

## Admin Roles

### Super Admin
- Manage all clinics and users
- Monitor system-wide analytics
- Access all clinic data
- System configuration

### Clinic Admin
- Manage their own clinic website
- Handle appointments and staff
- View clinic-specific analytics
- Cannot access other clinics

## Security Features

- Role-based access control
- JWT authentication
- Data isolation between clinics
- Secure API endpoints
- Input validation and sanitization

## Quick Start with Docker

```bash
# Clone and navigate to project
cd PROJECT 2.0

# Copy environment file
cp env.example .env

# Start all services
docker-compose up -d

# Access applications
# Main Website: http://localhost:3000
# Clinic Templates: http://localhost:3001
# Admin Panel: http://localhost:3002
# API Server: http://localhost:8000
# API Docs: http://localhost:8000/api/docs
```

## Development

### Backend Development
```bash
cd backend
pip install -r ../requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend Development
```bash
cd main-website
npm install
npm start
```

### Database Migrations 
```bash
cd backend
alembic revision --autogenerate -m "Description"
alembic upgrade head
```

## API Documentation

Interactive API documentation is available at:
- Swagger UI: `http://localhost:8000/api/docs`
- ReDoc: `http://localhost:8000/api/redoc`

## Default Super Admin

The system automatically creates a super admin on first startup:
- Email: `admin@healthcare.com`
- Password: `admin123`

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## License

MIT License - see LICENSE file for details 

---

## How to Use MySQL with FastAPI + SQLAlchemy

### 1. Install MySQL Driver

You need the `mysqlclient` or `PyMySQL` driver.  
The most common and easy-to-use is `PyMySQL`:

```sh
pip install pymysql
```

Or, if you want to use `mysqlclient` (requires MySQL development headers):

```sh
pip install mysqlclient
```

### 2. Update Your Database URL

In your `backend/app/core/database.py` (or wherever your config is), set the SQLAlchemy database URL for MySQL:

```python
SQLALCHEMY_DATABASE_URL = "mysql+pymysql://username:password@localhost/dbname"
```
- Replace `username`, `password`, and `dbname` with your actual MySQL credentials and database name.

### 3. Example SQLAlchemy Setup for MySQL

```python
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

SQLALCHEMY_DATABASE_URL = "mysql+pymysql://root:yourpassword@localhost/yourdatabase"

engine = create_engine(SQLALCHEMY_DATABASE_URL)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()
```

### 4. The Rest of Your Code Stays the Same

- Your models, API endpoints, and CRUD logic do not need to change.
- Only the connection string and driver are different.

---

## Summary

- **Yes, you can use MySQL!**
- Install the MySQL driver (`pymysql` is easiest).
- Change your database URL to use MySQL.
- Everything else in your FastAPI + SQLAlchemy code remains the same.

---

If you want, I can update your backend code to use MySQL and show you exactly what to change. Would you like me to do that? 

────────────────────────────────────────
STEP 0 Pick a routing strategy
────────────────────────────────────────
A. Sub-domain:  `clinicA.yourbrand.com`  
 • Best branding. Needs wildcard DNS + TLS.  
B. Path slug:  `yourbrand.com/c/clinicA`  
 • Easier DNS/TLS. Works behind any load-balancer.

Tell me which one you prefer; the code below assumes **path-slug** because it works everywhere, but I’ll point out the tiny changes for sub-domains.

────────────────────────────────────────
STEP 1 Add a Tenant table
────────────────────────────────────────
Create `backend/app/models/tenant.py`

```python
from sqlalchemy import Column, Integer, String, Boolean
from app.core.database import Base

class Tenant(Base):
    __tablename__ = "tenants"

    id          = Column(Integer, primary_key=True, index=True)
    slug        = Column(String(50), unique=True, index=True)   # “clinicA”
    name        = Column(String(100))
    logo_url    = Column(String(255), nullable=True)
    primary_color = Column(String(10), default="#2563eb")       # Tailwind blue-600
    is_active   = Column(Boolean, default=True)
```

Run the same `Base.metadata.create_all` script (or Alembic) to add the table.

────────────────────────────────────────
STEP 2 Attach tenant_id to every existing table
────────────────────────────────────────
• Add `tenant_id = Column(Integer, ForeignKey("tenants.id"))` to Clinic, Doctor, User, Appointment, Review.  
• Add an `Index("ix_<table>_tenant_id", tenant_id)` for performance.

────────────────────────────────────────
STEP 3 Resolve the current tenant per request
────────────────────────────────────────
Create a lightweight FastAPI dependency in **backend/app/core/tenant.py**

```python
from fastapi import Request, HTTPException, status, Depends
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from app.models.tenant import Tenant
from app.core.database import get_db

async def get_current_tenant(
    request: Request,
    db: AsyncSession = Depends(get_db)
) -> Tenant:
    """
    Resolve tenant from request.
    If you use path-slug:  /c/{slug}/...
    If you use sub-domain: derive from host header.
    """
    # --- PATH-BASED ---
    slug = request.path_params.get("tenant_slug")
    
    # --- SUBDOMAIN-BASED alternative ---
    # host = request.headers.get("host", "")
    # slug = host.split(".")[0]  # clinicA in clinicA.yourbrand.com
    
    if not slug:
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST,
                            detail="Tenant slug missing")
    result = await db.execute(select(Tenant).where(Tenant.slug == slug, Tenant.is_active == True))
    tenant = result.scalar_one_or_none()
    if not tenant:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND,
                            detail="Tenant not found or inactive")
    return tenant
```

────────────────────────────────────────
STEP 4 Enforce tenant isolation in DB queries
────────────────────────────────────────
A quick pattern (works today; you can refine later):

```python
async def list_clinics(
    tenant: Tenant = Depends(get_current_tenant),
    db: AsyncSession = Depends(get_db)
):
    result = await db.execute(
        select(Clinic).where(Clinic.tenant_id == tenant.id)
    )
    return result.scalars().all()
```

Do the same in every endpoint: always filter by `tenant_id = tenant.id` (or throw 403 if mismatched).

Advanced: write a custom SQLAlchemy query filter, or patch Session events, to auto-inject tenant filters.

────────────────────────────────────────
STEP 5 Change your API paths
────────────────────────────────────────
Example path-based routes:

```
GET /c/{tenant_slug}/clinics              – list clinics of tenant
GET /c/{tenant_slug}/clinics/{clinic_id}  – details
POST/PUT/…  (requires clinic-admin auth)
```

Mount your router with a prefix:

```python
api_router = APIRouter(prefix="/c/{tenant_slug}")
api_router.include_router(clinic_router, prefix="/clinics", tags=["clinics"])
```

If you go sub-domain, keep the old paths; the tenant is derived from `Host`.

────────────────────────────────────────
STEP 6 Front-end: capture tenant slug
────────────────────────────────────────
1. **Routing:**  
   Add a top-level React route:
   ```tsx
   <Route path="/c/:tenantSlug/*" element={<TenantWrapper />} />
   ```
2. **TenantWrapper component:**  
   • Read `tenantSlug` via `useParams()`.  
   • Fetch `GET /c/{tenantSlug}/meta` (a tiny endpoint that returns name, logo, theme colours).  
   • Store tenant data in React Context so every child component can access branding and include `tenantSlug` in all fetch URLs.  
   • Redirect `/` to `/c/:tenantSlug` for deep links if desired.

3. **Links & fetches:**  
   Replace:
   ```tsx
   fetch('/api/v1/clinics')
   ```
   with:
   ```tsx
   fetch(`/c/${tenantSlug}/clinics`)
   ```
   (A small wrapper around `fetch` or Axios makes this painless.)

────────────────────────────────────────
STEP 7 Role-based access
────────────────────────────────────────
1. Add `role` on User table (`clinic_admin`, `doctor`, `patient`, `super_admin`).  
2. In login endpoint, include `tenant_id` in JWT payload for tenant users.  
3. Protect admin routes with:
   ```python
   require_role("clinic_admin")
   ```
   AND verify `current_user.tenant_id == tenant.id`.

────────────────────────────────────────
STEP 8 Branding / theming
────────────────────────────────────────
Expose brand info from backend:

```python
@router.get("/meta", response_model=TenantMetaOut)
async def get_meta(tenant: Tenant = Depends(get_current_tenant)):
    return tenant   # or subset (name, logo_url, primary_color)
```

On React load, inject a `<style>` tag or CSS variable:

```tsx
document.documentElement.style.setProperty('--primary', tenant.primary_color);
```

In Tailwind, use `style={{ backgroundColor: 'var(--primary)' }}` or build CSS variables into your config.

────────────────────────────────────────
STEP 9 Testing tenant isolation
────────────────────────────────────────
1. Insert two tenants (`clinicA`, `clinicB`) + sample data with correct `tenant_id`s.  
2. Hit `/c/clinicA/clinics` – should show only A’s clinics.  
3. Login as clinic-admin A, attempt to `PUT` a clinic that belongs to B → should return 403.  
4. Ensure super-admin bypasses tenant filter.

────────────────────────────────────────
STEP 10 Optional niceties
────────────────────────────────────────
• Custom domains later: store `custom_domain` in Tenant table and map host header.  
• Feature flags per tenant (`has_reviews`, `has_video_consult`, etc.).  
• Billing: attach Stripe customer id & plan id to Tenant.

────────────────────────────────────────
Ready to implement?
────────────────────────────────────────
If this plan looks good, pick the first small slice:

1. Create Tenant model & migration  
2. Add `tenant_id` to Clinic only (start small)  
3. Build `get_current_tenant` dependency and one tenant-aware endpoint.  
4. Hook one React page to that endpoint.

Let me know which slice you’d like to start with and I’ll produce the exact code edits! 

────────────────────────────────────────
1. Driver & engine (already done)
────────────────────────────────
✓ `backend/app/core/config.py` now points to  
`mysql+pymysql://…`

✓ `backend/app/core/database.py` uses that URL in `create_async_engine`.

(If you want **async** I/O keep `mysql+aiomysql://…` instead of `pymysql` and add `aiomysql` to `pip` installs.)

────────────────────────────────
2. Remove PostgreSQL-only column types
────────────────────────────────
Several models still import types from
`sqlalchemy.dialects.postgresql`:

```python
from sqlalchemy.dialects.postgresql import UUID, ARRAY, POINT
```

MySQL does not understand those.  
Replace them as follows:

| Postgres type                | MySQL-safe replacement                           |
|------------------------------|--------------------------------------------------|
| `UUID(as_uuid=True)`         | `String(36)`  *(store UUID text)*               |
| `ARRAY(String)`              | `JSON` **or** simple `String` / separate table   |
| `POINT` (geo)                | `JSON` with `{ "lat": 12.3, "lng": 45.6 }` **or** two `Float` columns *(you already have `latitude` / `longitude`!*)

Files to edit:

```
backend/app/models/user.py        – UUID
backend/app/models/clinic.py      – UUID, ARRAY, POINT
backend/app/models/doctor.py      – UUID
backend/app/models/appointment.py – UUID
backend/app/models/review.py      – UUID
```

A quick UUID change example:

```python
import uuid
from sqlalchemy import String
# ...
id = Column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
```

────────────────────────────────
3. Update requirements / Dockerfile
────────────────────────────────
• Add `PyMySQL` **or** `aiomysql`  
• Remove `asyncpg`, `psycopg`, `libpq-dev` from the Dockerfile.

In `requirements.txt` (minimum):

```
fastapi
uvicorn[standard]
sqlalchemy[asyncio]
pymysql        # or aiomysql
pydantic-settings
python-dotenv
```

In `backend/Dockerfile` delete `libpq-dev` and keep only build-essentials.

────────────────────────────────
4. Migrations / table creation
────────────────────────────────
While you’re still prototyping, the `Base.metadata.create_all()` call in `main.py` will recreate tables with the new column types as soon as you:

```
pip install pymysql
uvicorn backend.main:app --reload
```

Production: switch to Alembic once schemas stabilise.

────────────────────────────────
5. Test the full flow
────────────────────────────────
1. `mysql -u root …` → create database & user  
2. Run backend → confirm tables appear in MySQL.  
3. Hit `/api/v1/auth/register` → a user row should be created with a `String(36)` id.  
4. Insert a sample clinic row; verify no errors from missing Array/Point types.

────────────────────────────────
Need code edits applied?
────────────────────────────────
If you’d like me to do the actual model edits (changing the import lines and columns) just say:

“Apply the UUID / ARRAY replacements now”

and I’ll produce the precise code patches. 

────────────────────────────────────────
1. Configuration / engine
────────────────────────────────────────
✓ `backend/app/core/config.py` points to  
 `mysql+pymysql://…`

✓ `backend/app/core/database.py` builds the engine from that URL.  
 (Good – the connection itself is MySQL.)

────────────────────────────────────────
2. Left-over PostgreSQL-specific bits
────────────────────────────────────────
File | Line(s) | What to fix
----|---------|-------------
`backend/app/models/user.py` | `from sqlalchemy.dialects.postgresql import UUID` | switch to `String(36)` UUID
`backend/app/models/clinic.py` | `UUID`, `POINT`, **and** `ARRAY(String)` | replace as below
`backend/app/models/doctor.py` | `UUID` | replace
`backend/app/models/appointment.py` | `UUID` | replace
`backend/app/models/review.py` | `UUID` | replace
`backend/Dockerfile` | installs `libpq-dev` (PostgreSQL libs) | delete that line
`requirements.txt` | `psycopg2-binary==2.9.9` | remove (Postgres driver)

No traces of `sqlite`, `asyncpg`, or other engines.

────────────────────────────────────────
3. How to replace the Postgres-only types
────────────────────────────────────────
Postgres type | MySQL-safe replacement
------------- | ----------------------
`UUID(as_uuid=True)` | `String(36)` with `default=lambda: str(uuid.uuid4())`
`ARRAY(String)` | `JSON` *(or plain comma-separated `String`, or a join table)*
`POINT` | already redundant; you have `latitude`/`longitude` (`Float`) – simply remove the import.

Example patch:

```python
# BEFORE
from sqlalchemy.dialects.postgresql import UUID
id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)

# AFTER
from sqlalchemy import String
id = Column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
```

For `specialties` in `Clinic`:

```python
specialties = Column(JSON, nullable=True)   # instead of ARRAY(String)
```

────────────────────────────────────────
4. Dependencies
────────────────────────────────────────
• Add `pymysql` (or `aiomysql` if you want fully async) to `requirements.txt`.  
• Remove `psycopg2-binary`.  
• Delete `libpq-dev` from the Dockerfile (keep `build-essential`).

────────────────────────────────────────
5. After the edits
────────────────────────────────────────
1. `pip install -r requirements.txt` (now with PyMySQL)  
2. `uvicorn backend.main:app --reload` – tables will auto-create in MySQL.  
3. Register a user → confirm row appears in MySQL with a 36-char UUID text id.  
4. Insert a sample clinic row → confirm no errors about ARRAY/POINT.

────────────────────────────────────────
Conclusion
────────────────────────────────────────
Apart from those model imports and the Postgres driver in requirements / Dockerfile, **everything else is already MySQL-ready**.  
If you’d like me to apply the exact code edits to replace the UUID / ARRAY / POINT types now, just let me know and I’ll patch the five model files plus `requirements.txt` and `Dockerfile`. 

──────────────────────────────
Fix options
──────────────────────────────
1. **Use a stable Python version (recommended)**
   ```powershell
   # install Python 3.11 (long-term wheel support)
   pyenv install 3.11.6          # if you use pyenv-win
   py -3.11 -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. **OR install the Rust tool-chain + build tools**
   1. Install Rust: https://rustup.rs (choose “Default MSVC”).  
   2. Ensure the **Build Tools for Visual Studio** (C++ workload) are installed.  
   3. Open a new Developer Command Prompt, activate your venv, run:
      ```powershell
      pip install --upgrade pip wheel setuptools
      pip install -r requirements.txt
      ```

3. **Wait for official wheels**  
   Packages will publish wheels for Python 3.13 once it’s officially released; until then stick with 3.11/3.12.

──────────────────────────────
What we recommend
──────────────────────────────
For production and easier CI/CD, **standardise on Python 3.11** (or 3.12 once all wheels are available).  
That avoids Rust and C-compiler headaches on Windows and in Docker images.

Once you switch to 3.11 and recreate your virtual environment, `pip install -r requirements.txt` should complete without that Rust build error.

Python reports SOABI: cp313-win_amd64          # you’re on Python 3.13
Computed rustc target triple: x86_64-pc-windows-msvc
Preparing metadata (pyproject.toml) did not run successfully 

────────────────────────
Fix it in three steps
────────────────────────
1. Activate (or create) a virtual environment —*recommended*  
```powershell
# if you already created venv earlier
.\venv\Scripts\activate              # PowerShell

# …or create one now (Python 3.11/3.12)
py -3.11 -m venv venv
.\venv\Scripts\activate
```

2. Install requirements (uvicorn is listed)  
```powershell
pip install -r requirements.txt
```
You should see something like  
`Successfully installed uvicorn-x.y.z …`

3. Run the server—two equivalent ways  
```powershell
# the plain executable (works once Scripts\ is on PATH because venv is active)
uvicorn backend.main:app --reload

# OR fully qualified (always works)
python -m uvicorn backend.main:app --reload
```

────────────────────────
If you still get “uvicorn not recognized”
────────────────────────
• Ensure you’re **inside** the venv (`(venv)` prompt).  
• Run `pip show uvicorn`—if it says “Package not found”, the install failed; run `pip install uvicorn[standard]`.  
• On a global install, verify that your user-site Scripts folder is on PATH:  
  `%USERPROFILE%\AppData\Roaming\Python\Python311\Scripts`.

Once `uvicorn` is reachable, the backend should start and listen on `http://127.0.0.1:8000`. 