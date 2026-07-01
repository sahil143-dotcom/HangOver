# 02 — Architecture: Three-Layer Memory for Indian Labor Exploitation

## High-Level System Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│  FRONTEND  (Next.js 16 + React 19 + TypeScript + Tailwind)       │
│  ─────────────────────────────────────────────────────────────   │
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐            │
│  │ Resume Wound │  │ Brand-Verify │  │ Wound Map    │            │
│  │ Test UI      │  │ Engine UI    │  │ (PostGIS)    │            │
│  └──────────────┘  └──────────────┘  └──────────────┘            │
│  ┌──────────────┐  ┌──────────────┐                               │
│  │ Forensics    │  │ Weekly Scar  │                               │
│  │ Diff UI      │  │ Letter View  │                               │
│  └──────────────┘  └──────────────┘                               │
│                                                                   │
│  TanStack Query polling append-only event log (~1.5s)            │
└──────────────────────────────────────────────────────────────────┘
                              ↓ HTTPS / JSON
┌──────────────────────────────────────────────────────────────────┐
│  BACKEND  (FastAPI + Python 3.12 + SQLAlchemy + SQLite)          │
│  ─────────────────────────────────────────────────────────────   │
│                                                                   │
│  API Routes (thin):                                              │
│  • POST /verify_recruiter     • POST /verify_agency              │
│  • POST /wound_score          • GET  /wound_map                  │
│  • GET  /scar_letter          • POST /log_scar                   │
│  • POST /upload_resume        • GET  /counters/brand_victim      │
│                                                                   │
│  Services Layer (one per concern):                               │
│  • whois_service.py          • linkedin_crosscheck.py           │
│  • mca21_service.py          • reddit_monitor.py                │
│  • cybercrime_scraper.py     • cognee_ingest.py                 │
│  • behavior_analyzer.py      • scar_letter_gen.py               │
│  • scoring_engine.py         • place_geo.py                     │
│                                                                   │
│  Background Runners (durable):                                   │
│  • whois_runner.py           • reddit_runner.py (hourly)         │
│  • cybercrime_runner.py (daily)                                  │
│  • cognee_layer1_sync.py (nightly)                               │
│  • weekly_letter_runner.py (Sun 9pm)                             │
└──────────────────────────────────────────────────────────────────┘
              ↓                              ↓
┌─────────────────────────────┐  ┌──────────────────────────────┐
│  COGNEE (3-layer memory)    │  │  SUPABASE (collective signal)│
│  ─────────────────────────  │  │  ──────────────────────────  │
│                              │  │                               │
│  L1: Global Impersonation    │  │  • Wound Map (PostGIS)        │
│      Knowledge Graph         │  │  • Anonymized scar feed       │
│      (shared, read-only)     │  │  • Brand-victim counters     │
│                              │  │  • Regional impersonation     │
│  L2: User Behavior           │  │    activity aggregates        │
│      Signature (per-user)    │  │                               │
│                              │  │                               │
│  L3: Personal Scar           │  │                               │
│      Ledger (per-user,       │  │                               │
│      append-only)            │  │                               │
└─────────────────────────────┘  └──────────────────────────────┘
              ↓
┌──────────────────────────────────────────────────────────────────┐
│  DATA INGESTION LAYER                                            │
│  ─────────────────────────────────────────────────────────────   │
│  • cybercrime.gov.in scraper    (daily, 03:00 IST)               │
│  • r/IndianJobs monitor         (hourly)                         │
│  • RBI advisory fetcher         (weekly)                         │
│  • NCRP cybercrime reports       (weekly, public PDF batch)      │
│  • WHOIS lookups                (on-demand per verification)     │
│  • LinkedIn cross-check         (on-demand per verification)     │
│  • MCA21 CIN lookup             (on-demand per agency verify)    │
└──────────────────────────────────────────────────────────────────┘
```

---

## 🧠 Cognee 3-Layer Memory Architecture (the heart)

### Layer 1: Global Impersonation Knowledge Graph *(shared, read-only)*

**Purpose:** "What impersonation tactics are active, where, and on whom?"

**Cognee Use-Case Mapping:** #02 Research & Knowledge Copilots

**Data Sources:**
- cybercrime.gov.in (daily scrape, public reports)
- NCRP annual reports (PDF batch ingest, weekly)
- RBI advisories on recruitment fraud (weekly fetch)
- r/IndianJobs archive (12+ months backfill + ongoing hourly monitor)
- r/developersIndia, r/IndiaInvestments (cross-validation)
- Public court records (consumer court judgments)

**Node Types:**
```python
class ScamArchetype(Node):
    name: str                          # "TCS HR Impersonation"
    alias_names: list[str]             # ["Tata Consultancy HR", "TCS Talent"]
    first_seen: datetime
    last_active: datetime
    active_status: bool

class Tactic(Node):
    name: str                          # "Urgency Bait"
    description: str
    language_patterns: list[str]       # ["within 24 hours", "limited seats"]

class SenderDomain(Node):
    domain: str
    whois_registration_date: datetime
    whois_registrar: str
    is_lookalike_of: str               # "tcs.com"
    prior_reports: int

class TargetDemographic(Node):
    role: str                          # "fresher", "experienced", "lateral"
    city: str
    experience_years: tuple[int, int]

class GeographicCluster(Node):
    city: str
    pincode: str
    active_archetypes: list[str]
    report_volume_7d: int
```

**Edge Types:**
```python
archetype --uses--> tactic
archetype --targets--> demographic
archetype --active_in--> geo_cluster
archetype --uses_domain--> sender_domain
sender_domain --impersonates--> real_brand
archetype --peaks_during--> time_window
```

**Build Cadence:** Daily cron + nightly Cognee re-sync. Built ONCE, traversed for every user.

**Sample Query:**
> *"What impersonation archetypes are currently active against freshers in Bangalore?"*
>
> → Cognee traverses: `TargetDemographic(role=fresher, city=Bangalore)` ←--targets-- `ScamArchetype` --active_in--> `GeographicCluster(city=Bangalore, active=True)` → returns ranked list with `report_volume_7d`

---

### Layer 2: User Behavior Signature *(per-user, evolving)*

**Purpose:** "How does THIS user respond to bait? What's their vulnerability pattern?"

**Cognee Use-Case Mapping:** #03 Never-Forget Workflows

**Data Sources:**
- Gmail OAuth (job-search emails only — filter by `to:` matching pattern + label)
- LinkedIn OAuth (InMail + connection-request acceptances from recruiters)
- User's manual logs (paste offer → app reads decision)

**Node Types:**
```python
class BehaviorEvent(Node):
    event_type: str                    # "email_reply", "telegram_click", "fee_engagement"
    timestamp: datetime
    source_channel: str                # "gmail", "linkedin", "whatsapp"
    sender_domain: str
    response_time_seconds: int
    response_action: str               # "replied", "clicked", "ignored", "blocked"
    sentiment: str                     # "urgent", "curious", "skeptical"

class VulnerabilityMarker(Node):
    marker_type: str                   # "urgency_response", "fee_tolerance", "channel_deflection"
    severity: float                    # 0.0 - 1.0
    first_detected: datetime
    last_triggered: datetime
    trigger_count_30d: int

class BehaviorSignature(Node):
    user_id: str
    baseline_reply_speed: float        # median across all events
    urgency_response_rate: float
    fee_engagement_rate: float
    channel_deflection_rate: float
    domain_trust_calibration: float    # verified vs unknown
    signature_updated: datetime
```

**Edge Types:**
```python
behavior_event --indicates--> vulnerability_marker
vulnerability_marker --contributes_to--> behavior_signature
behavior_event --received_from--> sender_domain
sender_domain --matches_archetype--> scam_archetype
```

**Build Cadence:** Real-time on new email sync (Gmail Pub/Sub webhook → behavior event → Cognee write). Idle: 15-min batch.

**Sample Query:**
> *"Has this user's urgency-response behavior gotten better or worse over 90 days?"*
>
> → Cognee traverses: `BehaviorSignature(user=X)` --updated--> timestamp → compare `urgency_response_rate` across 3 monthly snapshots → returns trend line

---

### Layer 3: Personal Scar Ledger *(per-user, append-only)*

**Purpose:** "What has this user encountered, decided, and learned?"

**Cognee Use-Case Mapping:** #05 Support & Customer Memory + #06 Learning & Tutoring

**Data Sources:**
- User's manual scar logs ("I fell for X and lost ₹Y")
- Auto-logs from Layer 2 (encounters that matched Layer 1 archetypes)
- Resume Wound Test history (monthly snapshots)
- Weekly Scar Letter archives (per-user)

**Node Types:**
```python
class Encounter(Node):
    offer_text_hash: str               # SHA-256 of pasted offer
    sender_domain: str
    archetype_matched: str
    decision: str                      # "rejected", "engaged", "fell_for"
    timestamp: datetime
    evidence_links: list[str]

class Scar(Node):
    encounter_ref: str                 # pointer to Encounter node
    loss_type: str                     # "money", "time", "data", "dignity"
    amount_lost: float                 # in INR if money
    duration_lost_hours: float
    logged_at: datetime
    consent_to_share: bool             # for Wound Map contribution

class Receipt(Node):
    encounter_ref: str
    decision_timestamp: datetime
    user_signature: str                # Ed25519 signature of (offer_hash + decision + timestamp)
    signature_verified: bool

class LessonLearned(Node):
    archetype_ref: str
    lesson_text: str                   # "TCS never asks for registration fees"
    learned_at: datetime
    reinforcement_count: int           # how many times reinforced via scar letter
```

**Edge Types:**
```python
encounter --resulted_in--> scar
encounter --signed_by--> receipt
encounter --taught--> lesson_learned
lesson_learned --reinforced_by--> scar_letter
scar --shared_to--> wound_map (if consent)
```

**Build Cadence:** Append-only. Every encounter = one write. Never deleted, never edited.

**Sample Query:**
> *"What has this user learned about TCS impersonation, and how often has that lesson been reinforced?"*
>
> → Cognee traverses: `Encounter(archetype='TCS HR Impersonation')` --taught--> `LessonLearned` ←--reinforced_by-- `ScarLetter(monthly)` → returns lesson text + reinforcement count

---

## 🔌 Service Boundaries (what each component owns)

| Service | Owns | Does NOT own |
|---|---|---|
| **Frontend** | UI, polling, optimistic updates, demo mode | Data persistence, scoring, scraping |
| **FastAPI Routes** | HTTP contracts, request validation, response shaping | Business logic, external API calls |
| **Services Layer** | Business logic, scoring algorithms, scrapers | HTTP handling, DB writes |
| **Background Runners** | Scheduled tasks, durable jobs, retry logic | Real-time user requests |
| **Cognee** | Memory writes, knowledge graph queries | Real-time UI, geospatial queries |
| **Supabase** | Wound map geo-queries, anonymized scar aggregation | Per-user memory, deep graph traversals |
| **Ingestion Layer** | External data acquisition, WHOIS, MCA21, LinkedIn cross-check | User-facing features |

---

## 🔄 Data Flow Examples (the critical paths)

### Flow 1: Resume Wound Test (30 seconds end-to-end)

```
User uploads resume.pdf + connects Gmail
        ↓
Frontend → POST /wound_score with resume + 30d emails
        ↓
FastAPI → behavior_analyzer.py
        ↓
  ├─ Parse resume (PDF → text → job-search intent extraction)
  ├─ Pull last 30d Gmail job-search emails (filtered)
  ├─ Extract BehaviorEvents per email
  ├─ Write events to Cognee Layer 2 (user behavior signature)
  └─ Compute VulnerabilityScore from aggregated events
        ↓
  ├─ Query Cognee: "What archetypes target freshers with this resume profile?"
  └─ Cross-reference with user's behavior signature
        ↓
FastAPI → scoring_engine.py returns JSON:
{
  "vulnerability_score": 73,
  "sub_scores": {
    "urgency_response": 78,
    "fee_tolerance": 64,
    "channel_deflection": 81,
    "domain_trust": 70
  },
  "primary_archetypes_targeting_you": ["TCS HR Impersonation", "Telegram Crypto Recruiter"],
  "recommendation": "Start with: Brand-Verification tutorial"
}
        ↓
Frontend renders Resume Wound Test screen (visceral opener)
```

---

### Flow 2: Brand-Verification (8 seconds end-to-end)

```
User pastes recruiter message: "From: careers@tcs-hrdesk.com..."
        ↓
Frontend → POST /verify_recruiter with raw message
        ↓
FastAPI → routes to 3 parallel services:
        ↓
  ├─ whois_service.py
  │    └─ WHOIS lookup on tcs-hrdesk.com
  │       Returns: registered Mar 4 2026, 5 days ago, registrar: NameCheap
  │       Match against Cognee Layer 1: sender_domain nodes
  │       Verdict: LOOKALIKE OF tcs.com (registered <30 days)
  │
  ├─ linkedin_crosscheck.py
  │    └─ Search "TCS HR Rajesh Kumar" on LinkedIn
  │       Returns: 0 matches with @tcs.com email
  │       Verdict: NO VERIFIED TCS HR WITH THIS NAME
  │
  └─ pattern_matcher.py
       └─ Hash message text → match against prior reports in Cognee
       └─ Cognee Layer 1: query archetype by message hash proximity
       └─ Returns: MATCHES archetype "TCS HR Impersonation" (94% confidence)
       └─ Returns: 47 other seekers received similar messages from 11 domains
        ↓
Services return → scoring_engine.py aggregates
        ↓
FastAPI returns JSON:
{
  "verdict": "IMPERSONATION",
  "confidence": 94,
  "evidence": {
    "whois": {"registered": "2026-03-04", "lookalike_of": "tcs.com"},
    "linkedin": {"verified_tcs_hr_with_this_name": 0},
    "pattern_match": {"archetype": "TCS HR Impersonation", "prior_reports": 47}
  },
  "brand_victim_alert": {
    "brand": "TCS",
    "reports_this_month": 47,
    "notified_alias": "talent-acquisition@tcs.com"
  },
  "recommendation": "BLOCK. Do not engage. Report to cybercrime.gov.in"
}
        ↓
Frontend renders Forensics Diff (side-by-side fake vs real TCS HR)
```

---

### Flow 3: Wound Map (real-time heatmap)

```
User opens /wound_map
        ↓
Frontend → GET /wound_map?city=bangalore&days=7&archetype=tcs_impersonation
        ↓
FastAPI → place_geo.py
        ↓
  ├─ Query Supabase PostGIS: anonymized scar reports matching filters
  │    Returns: 47 pins across Bangalore
  │    Each pin: lat, lng, anonymized_story, timestamp
  │
  └─ Query Cognee Layer 1: aggregate archetype stats for context
       Returns: total reports, trend, top sender domains
        ↓
FastAPI returns GeoJSON + stats:
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {"type": "Point", "coordinates": [77.5946, 12.9716]},
      "properties": {
        "anonymized_story": "Mar 12 — '₹500 registration' — lost ₹2000",
        "archetype": "TCS HR Impersonation",
        "consent_to_share": true
      }
    },
    ...47 more
  ],
  "stats": {
    "total_reports_7d": 47,
    "top_sender_domains": ["tcs-hrdesk.com", "tcs-careers.in", "tcs-talent.net"],
    "trend": "rising"  # vs prior 7d
  }
}
        ↓
Frontend renders Mapbox/Leaflet heatmap with pin clustering
```

---

### Flow 4: Weekly Scar Letter (Sunday 9pm IST)

```
cron trigger → weekly_letter_runner.py
        ↓
For each active user:
  ├─ Query Cognee Layer 3: encounters + scars + lessons_learned in last 7d
  ├─ Query Cognee Layer 2: behavior signature deltas vs prior week
  ├─ Query Cognee Layer 1: 3 anonymized cases from other seekers (similar profile)
  └─ scar_letter_gen.py composes:
       - "This week you saw 11 offers..."
       - "You rejected 9..."
       - "You were targeted 3x by..."
       - "Your scar-free streak: 23 days..."
       - "Here's what scammers tried on others like you..."
        ↓
Send via email (SendGrid) + push to in-app digest view
        ↓
Log send event to Cognee Layer 3 (lesson reinforcement)
```

---

## 🛡️ Failure Modes & Fallbacks (Tendril-grade resilience)

| Failure | Detection | Fallback |
|---|---|---|
| **Cognee unavailable** | Health check fails on startup | Local SQLite-backed graph cache (lite version, 7d rolling) |
| **WHOIS rate-limited** | HTTP 429 | Cached WHOIS results (24h TTL), domain-age approximation via DNS |
| **LinkedIn rate-limited** | HTTP 429 | Fallback to public profile search, fuzzy name match |
| **Gmail OAuth revoked** | Token expired on refresh | Switch to manual paste mode, alert user |
| **Supabase down** | Health check fails | Render Wound Map from Cognee geo-tagged scars (degraded) |
| **cybercrime.gov.in scrape blocked** | Empty response 3x in a row | Fallback to NCRP PDF batch + Reddit r/IndianJobs |
| **Scoring engine timeout** | >5s response | Return partial score with confidence flag, queue deep analysis |

**Every fallback has a `mock | live | cached` mode toggle for demo safety.**

---

## 🔐 Privacy & Security Boundaries

| Data | Where stored | Who can read | Encryption |
|---|---|---|---|
| Resume PDF | S3 / local FS (user session only) | User only | AES-256 at rest |
| Gmail OAuth tokens | Encrypted DB column | Backend only, scoped to job-search emails | AES-256-GCM |
| Behavior events | Cognee Layer 2 (per-user namespace) | User only | Cognee-native |
| Scar ledger | Cognee Layer 3 (per-user namespace) | User only | Cognee-native |
| Wound Map scar pins | Supabase (anonymized, consented only) | Public (heatmap view) | Hashed user_id + jittered geo |
| Brand-victim alerts | Outbound webhook to brand alias | Public aggregate only | TLS in transit |

**Zero raw email content leaves the user's session. Only structured behavior events + hashed offer text are written to Cognee.**

---

## 🧪 Testing Strategy (Tendril-grade: spec-driven, not vibe-coded)

- **150+ pytest tests** mapping each behavior to documented spec sections
- **Every Cognee query** has a unit test with mock knowledge graph
- **Every WHOIS / LinkedIn / MCA21 call** has a mock mode for offline testing
- **Every scoring algorithm** has golden-output tests (deterministic given input)
- **Every Wound Map query** has a fixture-based integration test
- **`kiro/` folder** ships with repo as auditable spec trail

---

**Architecture is locked. Cognee is the spine. Three layers, one purpose: ending impersonation.**