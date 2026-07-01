# 04 — Tech Stack: Libraries, Versions, Code Layout

## 🎯 Stack Philosophy

> **Build the spine first (Cognee + FastAPI + data ingestion). Wrap the demo UI last. Every dependency must earn its place by either compounding memory or shipping faster.**

Same execution DNA as Tendril: spec-driven, multi-provider LLM routing, durable background runners, demo-safety fallbacks.

---

## 🧱 Core Stack

### Backend

| Layer | Choice | Version | Why |
|---|---|---|---|
| **Language** | Python | 3.12 | Stable, async, type hints, eco-system |
| **API Framework** | FastAPI | 0.115+ | Async, typed, auto OpenAPI, perfect for judges reading code |
| **ORM** | SQLAlchemy | 2.0+ | Type-safe queries, migration support, audit-friendly |
| **DB (dev)** | SQLite | 3.45+ | Zero-config, file-based, demo-safe (no Postgres setup) |
| **DB (prod, future)** | PostgreSQL | 16+ | PostGIS geo support, JSON columns, scaling |
| **Memory Layer** | Cognee | 0.1.x+ | The structural spine — 3-layer knowledge graph memory |
| **Async Runtime** | Uvicorn | 0.32+ | Production-grade ASGI server |
| **Validation** | Pydantic | 2.9+ | Type-safe request/response, schema export |
| **Logging** | structlog | 24.4+ | JSON logs, secret-redacting, judge-friendly |
| **Testing** | pytest | 8.3+ | Same as Tendril — 150+ spec-driven tests |

### Frontend

| Layer | Choice | Version | Why |
|---|---|---|---|
| **Framework** | Next.js | 16.x | App Router, server components, fast demo builds |
| **UI Library** | React | 19.x | Server components + suspense for live data |
| **Language** | TypeScript | 5.6+ | Type safety across 5 feature surfaces |
| **Styling** | Tailwind CSS | 4.x | Rapid UI iteration, judge-friendly readability |
| **Data Fetching** | TanStack Query | 5.x | Polling-based live updates (no websockets needed) |
| **Maps** | Leaflet + react-leaflet | 4.x / 5.x | OSS, free, no Mapbox key needed for demo |
| **Tile Provider** | OpenStreetMap | - | Free, no API key, demo-safe |
| **Charts** | Recharts | 2.13+ | Behavior signature deltas, weekly trends |
| **Markdown** | react-markdown | 9.x | Render scar letter content safely |

### Data Ingestion

| Tool | Purpose | License |
|---|---|---|
| **PRAW** | Reddit r/IndianJobs monitor | BSD |
| **BeautifulSoup4** | cybercrime.gov.in scraper | MIT |
| **requests + httpx** | HTTP clients (sync + async) | Apache 2.0 |
| **python-whois** | Domain registration lookup | MIT |
| **rdap** | Modern WHOIS (RDAP protocol) | Apache 2.0 |
| **linkedin-api** *(unofficial, demo-only)* | Public profile search | MIT |
| **PyPDF2 / pdfplumber** | Resume PDF parsing | BSD / MIT |

### LLM Layer (multi-provider, like Tendril)

| Provider | Use Case | Model |
|---|---|---|
| **AI/ML API** (OpenAI-compatible gateway) | Entity extraction, archetype matching | `gpt-4o-mini` (cheap path) |
| **AI/ML API** | Brief generation, scar letter copy | `gpt-4o` (quality path) |
| **Local fallback** | Deterministic scoring (no LLM dependency) | handcrafted rules |

**Pattern from Tendril:** Use cheap model for extraction, expensive model for prose. Always have deterministic fallback.

### External Services (demo-safe fallbacks)

| Service | Purpose | Fallback |
|---|---|---|
| **Cognee Cloud** | 3-layer memory | Local SQLite-backed graph cache |
| **Supabase** | Wound Map (PostGIS) | Render from Cognee geo-tagged scars |
| **SendGrid** | Weekly Scar Letter email | In-app digest view only |
| **GitHub OAuth** | User login (judges can fork) | Email + magic link fallback |

---

## 📁 Code Layout

```
impersonation-ledger/
├── README.md                              ← project overview (you are here)
├── docs/                                  ← this documentation folder
│   ├── 00-README.md
│   ├── 01-concept.md
│   ├── 02-architecture.md
│   ├── 03-data-plan.md
│   ├── 04-tech-stack.md
│   ├── 05-mvp-build-plan.md
│   ├── 06-demo-script.md
│   ├── 07-pitch-deck.md
│   ├── 08-risks-and-answers.md
│   ├── 09-future-roadmap.md
│   └── 10-judging-alignment.md
│
├── kiro/                                  ← auditable spec trail (Tendril pattern)
│   ├── 01-product-spec.md
│   ├── 02-architecture-decisions.md
│   ├── 03-data-contracts.md
│   ├── 04-test-coverage-map.md
│   └── 05-demo-flow-spec.md
│
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                       ← FastAPI app entry
│   │   ├── config.py                     ← env, secrets, mode toggle
│   │   │
│   │   ├── api/                          ← thin HTTP routes
│   │   │   ├── verify_recruiter.py
│   │   │   ├── verify_agency.py
│   │   │   ├── wound_score.py
│   │   │   ├── wound_map.py
│   │   │   ├── scar_letter.py
│   │   │   ├── log_scar.py
│   │   │   └── counters.py
│   │   │
│   │   ├── services/                     ← business logic, one per concern
│   │   │   ├── whois_service.py
│   │   │   ├── linkedin_crosscheck.py
│   │   │   ├── mca21_service.py
│   │   │   ├── pattern_matcher.py
│   │   │   ├── behavior_analyzer.py
│   │   │   ├── scoring_engine.py
│   │   │   ├── scar_letter_gen.py
│   │   │   ├── resume_parser.py
│   │   │   └── archetype_classifier.py
│   │   │
│   │   ├── cognee/                       ← 3-layer memory adapter
│   │   │   ├── __init__.py
│   │   │   ├── layer1_global.py          ← impersonation knowledge graph
│   │   │   ├── layer2_behavior.py        ← user behavior signature
│   │   │   ├── layer3_scar_ledger.py     ← personal scar ledger
│   │   │   └── fallback_cache.py         ← SQLite-backed when Cognee down
│   │   │
│   │   ├── db/
│   │   │   ├── __init__.py
│   │   │   ├── models.py                 ← SQLAlchemy ORM
│   │   │   ├── session.py                ← DB session factory
│   │   │   └── migrations/               ← Alembic migrations
│   │   │
│   │   ├── runners/                      ← durable background jobs
│   │   │   ├── whois_runner.py
│   │   │   ├── reddit_runner.py          ← hourly r/IndianJobs monitor
│   │   │   ├── cybercrime_runner.py      ← daily cybercrime.gov.in scrape
│   │   │   ├── cognee_layer1_sync.py     ← nightly knowledge graph update
│   │   │   └── weekly_letter_runner.py   ← Sunday 9pm IST
│   │   │
│   │   ├── llm/                          ← multi-provider LLM routing
│   │   │   ├── __init__.py
│   │   │   ├── router.py                 ← cheap vs expensive path
│   │   │   ├── extractor.py              ← entity extraction
│   │   │   └── prose_gen.py              ← brief + scar letter copy
│   │   │
│   │   └── utils/
│   │       ├── auth.py                   ← OAuth flow, magic link
│   │       ├── hashing.py                ← SHA-256, Ed25519
│   │       ├── geo.py                    ← pincode → lat/lng
│   │       └── validators.py             ← input sanitization
│   │
│   ├── tests/                            ← 150+ pytest tests
│   │   ├── conftest.py
│   │   ├── test_whois_service.py
│   │   ├── test_pattern_matcher.py
│   │   ├── test_scoring_engine.py
│   │   ├── test_cognee_layer1.py
│   │   ├── test_cognee_layer2.py
│   │   ├── test_cognee_layer3.py
│   │   ├── test_wound_map.py
│   │   ├── test_scar_letter.py
│   │   ├── test_api_routes.py
│   │   ├── test_fallbacks.py
│   │   └── fixtures/
│   │       ├── archetypes.json
│   │       ├── sample_offers.json
│   │       └── sample_resumes/
│   │
│   ├── scripts/
│   │   ├── seed_demo_data.py
│   │   ├── backfill_reddit.py            ← 12-month archive scrape
│   │   └── export_user_data.py           ← GDPR/DPDP compliance
│   │
│   ├── requirements.txt
│   ├── pyproject.toml
│   ├── .env.example
│   └── README.md
│
├── frontend/
│   ├── app/                              ← Next.js 16 App Router
│   │   ├── layout.tsx
│   │   ├── page.tsx                      ← landing
│   │   ├── wound-test/
│   │   │   └── page.tsx                  ← Resume Wound Test UI
│   │   ├── verify/
│   │   │   ├── recruiter/page.tsx         ← Brand-Verification UI
│   │   │   └── agency/page.tsx           ← Placement Agency Forensics
│   │   ├── wound-map/
│   │   │   └── page.tsx                  ← live heatmap
│   │   ├── scar-letter/
│   │   │   └── page.tsx                  ← weekly digest view
│   │   └── api/                          ← Next.js API routes (thin proxies)
│   │
│   ├── components/
│   │   ├── ui/                           ← primitives
│   │   ├── WoundScoreCard.tsx
│   │   ├── ForensicsDiff.tsx             ← side-by-side fake vs real
│   │   ├── AgencyForensicsCard.tsx
│   │   ├── WoundMapHeatmap.tsx
│   │   ├── ScarLetter.tsx
│   │   └── BrandVictimCounter.tsx
│   │
│   ├── lib/
│   │   ├── api.ts                        ← typed backend client
│   │   ├── types.ts                      ← shared types
│   │   └── format.ts                     ← INR, dates, percentages
│   │
│   ├── public/
│   │   └── demo/                         ← pre-loaded demo screenshots
│   │
│   ├── package.json
│   ├── tsconfig.json
│   ├── tailwind.config.ts
│   └── next.config.js
│
├── demo_data/                            ← pre-seeded demo assets
│   ├── archetypes.json
│   ├── bangalore_wound_pins.geojson
│   ├── fake_tcs_hr_offer.txt
│   ├── real_tcs_hr_offer.txt
│   ├── sample_resumes/
│   └── brand_victim_counters.json
│
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🔧 Environment Setup

### Prerequisites

```bash
# Python 3.12
python --version  # should be 3.12.x

# Node 20+
node --version    # should be v20.x

# uv (fast Python package manager)
pip install uv
```

### Backend Setup

```bash
cd backend/
uv venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

uv pip install -r requirements.txt

# Initialize DB
alembic upgrade head

# Seed demo data
python scripts/seed_demo_data.py

# Run dev server
uvicorn app.main:app --reload --port 8000
```

### Frontend Setup

```bash
cd frontend/
npm install

# Run dev server
npm run dev  # http://localhost:3000
```

### Environment Variables (`.env`)

```bash
# Mode toggle (mock | live | cached) — critical for demo safety
DEMO_MODE=mock

# Cognee
COGNEE_API_KEY=your_key_here
COGNEE_TENANT=impersonation-ledger

# AI/ML API (OpenAI-compatible)
AIML_API_KEY=your_key_here
AIML_BASE_URL=https://api.aimlapi.com/v1

# Supabase (Wound Map)
SUPABASE_URL=https://your_project.supabase.co
SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_KEY=your_service_key

# SendGrid (Weekly Scar Letter)
SENDGRID_API_KEY=your_key_here

# GitHub OAuth (judges can fork)
GITHUB_CLIENT_ID=your_client_id
GITHUB_CLIENT_SECRET=your_secret

# Reddit (r/IndianJobs monitor)
REDDIT_CLIENT_ID=your_id
REDDIT_CLIENT_SECRET=your_secret
REDDIT_USER_AGENT=impersonation-ledger/0.1

# Logging
LOG_LEVEL=INFO
LOG_SECRET_PATTERNS=api_key,token,password
```

---

## 📦 requirements.txt

```txt
# Core
fastapi==0.115.6
uvicorn[standard]==0.32.1
pydantic==2.10.3
pydantic-settings==2.7.0
sqlalchemy==2.0.36
alembic==1.14.0
aiosqlite==0.20.0

# Memory
cognee==0.1.0  # pin to latest stable

# LLM
openai==1.59.8  # OpenAI-compatible client
tiktoken==0.8.0

# Data ingestion
praw==7.8.1
beautifulsoup4==4.12.3
httpx==0.28.1
python-whois==0.9.5
pdfplumber==0.11.4
python-multipart==0.0.20

# Auth
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
authlib==1.4.1

# Geo
pgeocode==0.5.0
geopy==2.4.1

# Email
sendgrid==6.11.0

# Logging & utils
structlog==24.4.0
python-dotenv==1.0.1
tenacity==9.0.0  # retries

# Testing
pytest==8.3.4
pytest-asyncio==0.25.0
pytest-cov==6.0.0
faker==33.1.0
freezegun==1.5.1

# Code quality
ruff==0.8.4
mypy==1.13.0
```

---

## 📦 frontend/package.json

```json
{
  "name": "impersonation-ledger-frontend",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "type-check": "tsc --noEmit"
  },
  "dependencies": {
    "next": "^16.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "@tanstack/react-query": "^5.62.0",
    "leaflet": "^1.9.4",
    "react-leaflet": "^5.0.0",
    "react-markdown": "^9.0.1",
    "recharts": "^2.13.0",
    "date-fns": "^4.1.0",
    "clsx": "^2.1.1"
  },
  "devDependencies": {
    "@types/leaflet": "^1.9.14",
    "@types/node": "^22.10.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "typescript": "^5.6.0",
    "tailwindcss": "^4.0.0",
    "postcss": "^8.4.49",
    "autoprefixer": "^10.4.20",
    "eslint": "^9.16.0",
    "eslint-config-next": "^16.0.0"
  }
}
```

---

## 🎭 Demo Mode Toggle (the Tendril-grade safety net)

Every external dependency has 3 modes: **mock | live | cached**.

```python
# config.py
class DemoMode(str, Enum):
    MOCK = "mock"           # No external calls; pure local data
    LIVE = "live"           # Real external calls
    CACHED = "cached"       # Real calls once, cache forever

# Toggle via env var
DEMO_MODE = os.getenv("DEMO_MODE", "mock")

# Service-level mode enforcement
class ModeAwareService:
    def __init__(self):
        self.mode = DEMO_MODE

    async def call_external(self, endpoint):
        if self.mode == "mock":
            return self.get_mock_response(endpoint)
        elif self.mode == "cached":
            cache_key = f"external:{endpoint}"
            if cached := cache.get(cache_key):
                return cached
            response = await self.live_call(endpoint)
            cache.set(cache_key, response, ttl=999999)
            return response
        else:  # live
            return await self.live_call(endpoint)
```

**Why this matters:** Judges will pull the demo at 11pm the night before. If a WHOIS lookup fails, the demo breaks. With `DEMO_MODE=cached`, the demo runs offline forever after the first call.

---

## 🧪 Testing Strategy (Tendril-grade: 150+ spec-driven tests)

### Test Pyramid

```
                    ┌─────────────────┐
                    │   E2E Tests      │  ← 10 tests (demo flow happy path)
                    │   (Playwright)   │
                    ├─────────────────┤
                    │  Integration     │  ← 30 tests (API + DB + Cognee)
                    │  Tests           │
                    ├─────────────────┤
                    │  Service Unit    │  ← 80 tests (one per concern)
                    │  Tests           │
                    ├─────────────────┤
                    │  Utility Unit    │  ← 30 tests (hashing, geo, validators)
                    │  Tests           │
                    └─────────────────┘
```

### Coverage Map

| File | Tests | Coverage Target |
|---|---|---|
| `whois_service.py` | 12 | 95% |
| `pattern_matcher.py` | 15 | 95% |
| `scoring_engine.py` | 18 | 98% (deterministic — must be 100%) |
| `cognee/layer1_global.py` | 12 | 90% |
| `cognee/layer2_behavior.py` | 14 | 90% |
| `cognee/layer3_scar_ledger.py` | 12 | 90% |
| `behavior_analyzer.py` | 16 | 95% |
| `scar_letter_gen.py` | 8 | 90% |
| `wound_map.py` (API) | 10 | 90% |
| `verify_recruiter.py` (API) | 12 | 95% |
| `verify_agency.py` (API) | 8 | 90% |
| `wound_score.py` (API) | 8 | 95% |
| `fallbacks.py` | 8 | 100% (every fallback must work) |
| **Total** | **150+** | **93%+** |

### Golden Output Tests (the determinism guarantee)

```python
# test_scoring_engine.py
def test_tcs_hr_impersonation_scores_94_confidence():
    """Given the demo TCS HR offer, scoring must return exactly 94."""
    offer = load_fixture("fake_tcs_hr_offer.txt")
    result = scoring_engine.verify(offer)
    assert result.confidence == 94
    assert result.verdict == "IMPERSONATION"
    assert result.claimed_brand == "TCS"
    assert "tcs-hrdesk.com" in result.evidence["whois"]["domain"]

def test_real_razorpay_hr_scores_verified():
    """Given a verified real Razorpay HR, scoring must return VERIFIED."""
    offer = load_fixture("real_razorpay_hr_offer.txt")
    result = scoring_engine.verify(offer)
    assert result.verdict == "VERIFIED"
    assert result.confidence >= 90
```

---

## 🛠️ LLM Routing (the cost discipline from Tendril)

```python
# llm/router.py
class LLMRouter:
    """Two-tier routing: cheap for extraction, expensive for prose."""

    async def extract_entities(self, offer_text: str) -> dict:
        """Cheap path: gpt-4o-mini for structured extraction."""
        return await self.call(
            model="gpt-4o-mini",
            prompt=EXTRACTION_PROMPT,
            input=offer_text,
            response_format={"type": "json_object"},
        )

    async def generate_brief(self, evidence: dict) -> str:
        """Quality path: gpt-4o for human-readable brief."""
        return await self.call(
            model="gpt-4o",
            prompt=BRIEF_PROMPT,
            input=evidence,
        )

    async def generate_scar_letter(self, user_data: dict) -> str:
        """Quality path: gpt-4o for weekly digest prose."""
        return await self.call(
            model="gpt-4o",
            prompt=SCAR_LETTER_PROMPT,
            input=user_data,
        )

    async def call(self, model: str, prompt: str, input, **kwargs):
        if DEMO_MODE == "mock":
            return self.get_mock_response(model, input)
        # Live call via AI/ML API gateway
        return await openai_client.chat.completions.create(
            model=model,
            messages=[
                {"role": "system", "content": prompt},
                {"role": "user", "content": str(input)},
            ],
            **kwargs,
        )
```

**Cost discipline:** ~$0.001 per extraction, ~$0.01 per brief, ~$0.02 per scar letter. Full demo run costs < $0.50.

---

## 📊 Code Quality Gates (judge-friendly)

```bash
# Run before every commit
ruff check backend/
mypy backend/
pytest backend/tests/ -v --cov=app --cov-report=term-missing

# Lint + type-check frontend
cd frontend/
npm run lint
npm run type-check
npm run build
```

**CI workflow** (`.github/workflows/ci.yml`) runs on every push:
- Backend: ruff + mypy + pytest (must pass 95% coverage)
- Frontend: eslint + tsc + build (must succeed)

---

## 🔌 Integration Points (what talks to what)

```
User Browser
    ↓ HTTPS
Next.js Frontend
    ↓ JSON over HTTP
FastAPI Backend
    ├─→ Cognee Cloud (3-layer memory)
    ├─→ Supabase (Wound Map geo-queries)
    ├─→ AI/ML API (LLM extraction + prose)
    ├─→ Google Gmail API (job-search emails only)
    ├─→ GitHub OAuth (judge login)
    └─→ External data sources
        ├─→ cybercrime.gov.in (scraper, daily)
        ├─→ r/IndianJobs (PRAW, hourly)
        ├─→ WHOIS / RDAP (per-verification)
        ├─→ MCA21 (per-agency-verification)
        └─→ LinkedIn public search (per-verification)
```

---

## ✅ Setup Checklist (for Day 1)

- [ ] Python 3.12 installed
- [ ] Node 20+ installed
- [ ] uv installed (`pip install uv`)
- [ ] Repo cloned + venv created
- [ ] `requirements.txt` installed
- [ ] `.env` filled out (start with `DEMO_MODE=mock`)
- [ ] `npm install` in frontend/
- [ ] `alembic upgrade head` ran successfully
- [ ] `python scripts/seed_demo_data.py` completed
- [ ] `uvicorn app.main:app --reload` returns 200 on `/health`
- [ ] `npm run dev` shows landing page at `localhost:3000`
- [ ] All 150+ tests pass (`pytest -v`)

---

**Stack is locked. Code layout mirrors Tendril. Every dependency earns its place. We ship.**