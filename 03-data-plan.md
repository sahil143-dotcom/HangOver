# 03 — Data Plan: Sources, Schema, Ethics, Fallback

## 🎯 Data Philosophy

> **We collect the minimum needed to verify identities and protect brands. We never read full email bodies — only structured behavioral signals. We never sell personal data. We never share scars without explicit consent.**

---

## 📊 Data Sources (ranked by criticality)

### Tier 1: Critical (must have, no fallback possible)

| Source | Type | Access | Cadence | Volume estimate |
|---|---|---|---|---|
| **cybercrime.gov.in** | Public scam reports | Web scrape (public CSV/PDF) | Daily 03:00 IST | 50-200 new reports/day |
| **NCRP Annual Reports** | Public PDF | Download + parse | Weekly batch | 12 PDFs/year, ~500 pages each |
| **r/IndianJobs** | Reddit archive | PRAW API (public) | Hourly monitor | 50-100 posts/day, 12mo backfill |
| **WHOIS** | Domain registration | python-whois + RDAP | On-demand | ~20 lookups/verification |
| **MCA21 CIN** | Company registration | Public search API | On-demand | ~5 lookups/verification |
| **Gmail OAuth** | User's job-search emails | Google OAuth, scoped `gmail.readonly` | Real-time webhook | User's own data only |

### Tier 2: Important (high value, fallback exists)

| Source | Type | Access | Cadence | Fallback |
|---|---|---|---|---|
| **r/developersIndia** | Reddit cross-validation | PRAW | Daily | Skip if down |
| **r/IndiaInvestments** | Crypto scam variants | PRAW | Daily | Skip if down |
| **Consumer court judgments** | Public case data | Web scrape (district courts) | Weekly | Use cybercrime.gov.in only |
| **LinkedIn public profiles** | Recruiter verification | Public search (rate-limited) | On-demand | Fuzzy name match only |
| **RBI advisories** | Recruitment fraud alerts | RBI website RSS | Weekly | Use NCRP reports only |

### Tier 3: Nice-to-have (future roadmap, not MVP)

| Source | Type | Reason deferred |
|---|---|---|
| Telegram channel monitoring | Public channels | ToS risk, low signal density |
| Twitter/X scam reports | Search API | High noise, low verification |
| Naukri/Monster listings | Scraping | ToS risk, requires auth |
| Paytm/UPI fraud reports | Restricted access | Not public |

---

## 📐 Data Schema (SQL + Cognee + Supabase)

### SQLite Tables (FastAPI backend)

```sql
-- Per-user session data
CREATE TABLE users (
    user_id TEXT PRIMARY KEY,              -- UUID
    email_hash TEXT NOT NULL,              -- SHA-256 of email (PII protection)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_active TIMESTAMP,
    consent_gmail BOOLEAN DEFAULT 0,
    consent_linkedin BOOLEAN DEFAULT 0,
    consent_wound_map BOOLEAN DEFAULT 0,
    weekly_letter_opt_in BOOLEAN DEFAULT 1
);

-- Verification audit log (for "show your work" transparency)
CREATE TABLE verifications (
    verification_id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    verified_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    offer_text_hash TEXT NOT NULL,         -- SHA-256, never plaintext
    claimed_brand TEXT,                    -- "TCS", "Infosys", etc.
    claimed_sender TEXT,
    verdict TEXT NOT NULL,                 -- "VERIFIED", "IMPERSONATION", "INCONCLUSIVE"
    confidence INTEGER NOT NULL,           -- 0-100
    evidence_json TEXT,                    -- JSON blob
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- Wound Map scars (opt-in only, anonymized)
CREATE TABLE wound_map_scars (
    scar_id TEXT PRIMARY KEY,
    city TEXT NOT NULL,
    pincode TEXT,
    lat REAL,
    lng REAL,
    archetype TEXT NOT NULL,
    anonymized_story TEXT NOT NULL,
    reported_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    user_id_hash TEXT,                     -- hashed, not plaintext
    consent_to_share BOOLEAN DEFAULT 0,
    amount_lost_inr REAL,
    loss_type TEXT                         -- "money", "time", "data"
);

-- Brand-victim counters (aggregate, public)
CREATE TABLE brand_victim_counters (
    brand TEXT PRIMARY KEY,
    reports_7d INTEGER DEFAULT 0,
    reports_30d INTEGER DEFAULT 0,
    reports_total INTEGER DEFAULT 0,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    top_archetype TEXT,
    notified_alias TEXT
);

-- Resume Wound Test history (monthly snapshots)
CREATE TABLE wound_score_history (
    snapshot_id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    snapshot_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    vulnerability_score INTEGER NOT NULL,
    urgency_response INTEGER,
    fee_tolerance INTEGER,
    channel_deflection INTEGER,
    domain_trust INTEGER,
    primary_archetypes TEXT,               -- JSON list
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- Weekly scar letter log
CREATE TABLE scar_letters (
    letter_id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    encounters_count INTEGER,
    rejections_count INTEGER,
    scar_free_streak_days INTEGER,
    letter_content TEXT,                   -- markdown
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

### Cognee Schema (3-layer memory)

**Layer 1: Global Impersonation Knowledge Graph** *(see 02-architecture.md for full node/edge definitions)*

```python
# Node: ScamArchetype
{
  "name": "TCS HR Impersonation",
  "aliases": ["Tata Consultancy HR", "TCS Talent Acquisition"],
  "first_seen": "2025-08-12",
  "last_active": "2026-03-18",
  "active_status": True,
  "report_volume_7d": 47,
  "report_volume_30d": 203,
  "victim_demographics": ["fresher", "0-2yr_experience"],
  "geographic_spread": ["Bangalore", "Hyderabad", "Pune", "Chennai"]
}

# Edge: archetype → uses → tactic
{
  "source": "TCS HR Impersonation",
  "target": "Urgency Bait",
  "weight": 0.87,                          # 87% of reports use this tactic
  "sample_phrases": ["within 24 hours", "limited seats", "immediate joining"]
}

# Edge: archetype → uses_domain → sender_domain
{
  "source": "TCS HR Impersonation",
  "target_sender_domain": "tcs-hrdesk.com",
  "first_seen": "2026-03-04",
  "whois_age_days": 14,
  "lookalike_of": "tcs.com",
  "reports_count": 23
}
```

**Layer 2: User Behavior Signature** *(see 02-architecture.md)*

```python
# Node: BehaviorEvent
{
  "user_id": "hashed_user_xyz",
  "event_type": "email_reply",
  "timestamp": "2026-03-18T14:23:00Z",
  "source_channel": "gmail",
  "sender_domain": "tcs-hrdesk.com",
  "response_time_seconds": 384,
  "response_action": "replied",
  "sentiment": "urgent"
}

# Node: BehaviorSignature
{
  "user_id": "hashed_user_xyz",
  "baseline_reply_speed_seconds": 720,
  "urgency_response_rate": 0.78,           # 78% of urgency messages get replied
  "fee_engagement_rate": 0.21,
  "channel_deflection_rate": 0.65,
  "domain_trust_calibration": 0.42,        # 42% of unknown domains engaged
  "signature_updated": "2026-03-18T15:00:00Z"
}
```

**Layer 3: Personal Scar Ledger** *(see 02-architecture.md)*

```python
# Node: Encounter
{
  "encounter_id": "enc_abc123",
  "user_id": "hashed_user_xyz",
  "offer_text_hash": "sha256:9f8e7d6c5b...",
  "sender_domain": "tcs-hrdesk.com",
  "archetype_matched": "TCS HR Impersonation",
  "decision": "rejected",
  "timestamp": "2026-03-18T14:25:00Z",
  "evidence_links": ["https://cybercrime.gov.in/report/12345"]
}

# Node: Scar
{
  "scar_id": "scar_def456",
  "encounter_ref": "enc_abc123",
  "loss_type": "money",
  "amount_lost_inr": 2000,
  "duration_lost_hours": 4.5,
  "logged_at": "2026-03-15T10:00:00Z",
  "consent_to_share": True
}

# Node: Receipt (signed decision)
{
  "receipt_id": "rec_ghi789",
  "encounter_ref": "enc_abc123",
  "decision_timestamp": "2026-03-18T14:25:00Z",
  "user_signature": "ed25519:5a8c9d...",
  "signature_verified": True
}
```

### Supabase Schema (Wound Map collective)

```sql
-- Wound map pins (PostGIS)
CREATE TABLE wound_pins (
    pin_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location GEOGRAPHY(POINT, 4326) NOT NULL,
    city TEXT NOT NULL,
    pincode TEXT,
    archetype TEXT NOT NULL,
    anonymized_story TEXT NOT NULL,
    reported_at TIMESTAMPTZ DEFAULT NOW(),
    consent_verified BOOLEAN NOT NULL,
    -- No user_id column. Truly anonymized.
);

CREATE INDEX wound_pins_location_idx ON wound_pins USING GIST (location);
CREATE INDEX wound_pins_archetype_idx ON wound_pins (archetype);
CREATE INDEX wound_pins_reported_at_idx ON wound_pins (reported_at DESC);

-- Brand-victim alerts (outbound webhook log)
CREATE TABLE brand_alerts (
    alert_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    brand TEXT NOT NULL,
    reports_count INTEGER NOT NULL,
    period_start DATE NOT NULL,
    period_end DATE NOT NULL,
    webhook_url TEXT,
    webhook_status TEXT,                    -- "pending", "sent", "failed"
    sent_at TIMESTAMPTZ,
    response_body TEXT
);
```

---

## 🔐 Privacy & Ethics Framework

### Data Minimization Principle

> **We never store raw email content. Only structured behavior events + hashed offer text.**

When Gmail OAuth is connected:
- ✅ Read: sender, subject, timestamp, response action, sentiment
- ❌ Read: full body, attachments, contacts list, calendar

When user pastes an offer:
- ✅ Store: SHA-256 hash of text (for duplicate detection)
- ✅ Store: extracted entities (sender domain, claimed brand, urgency phrases)
- ❌ Store: full plaintext (forgotten after session)

### Consent Flow (mandatory before any data access)

```
User connects Gmail
        ↓
Consent screen (plain language):
  ┌────────────────────────────────────────────────────────────┐
  │  📋 WHAT WE'LL READ FROM YOUR GMAIL                         │
  │                                                              │
  │  ✓ Sender domain + display name                              │
  │  ✓ Subject line (first 80 chars)                             │
  │  ✓ Timestamp                                                 │
  │  ✓ Whether you replied / clicked                             │
  │                                                              │
  │  ✗ We will NEVER read email bodies                          │
  │  ✗ We will NEVER see your contacts                           │
  │  ✗ We will NEVER share your data with brands                 │
  │                                                              │
  │  You can revoke access anytime.                              │
  │  Your data is encrypted at rest and never sold.              │
  │                                                              │
  │  [Decline]  [I Consent]                                      │
  └────────────────────────────────────────────────────────────┘
        ↓
OAuth scope: https://www.googleapis.com/auth/gmail.readonly
        ↓
Filter: only emails matching job-search patterns
        ↓
Extract behavior events → write to Cognee Layer 2
        ↓
Raw emails never persisted
```

### Wound Map Consent (separate, opt-in)

```
When user logs a scar:
        ↓
Consent prompt:
  "Would you like this scar to appear on the public Wound Map?
   Your story will be anonymized (no name, no email, no employer).
   Only the city + archetype + brief story will be shown.
   You can revoke consent anytime and it disappears immediately.

   [Keep Private]  [Share Anonymously]"
        ↓
If share: write to Supabase wound_pins with consent_verified=true
If revoke: DELETE from wound_pins + log revocation event
```

### GDPR / India DPDP Act Compliance

| Requirement | How we comply |
|---|---|
| Right to access | `/api/export_data` returns all user data in JSON |
| Right to erasure | `/api/delete_account` purges Cognee L2 + L3 + SQLite + Supabase scars |
| Right to rectification | User can edit any logged scar/encounter |
| Data portability | Export in JSON + CSV |
| Purpose limitation | Data used ONLY for verification + scar letter + wound map (consented) |
| Storage limitation | Wound Map pins auto-expire after 12 months (configurable) |
| Breach notification | 72-hour breach disclosure process documented |

### Sensitive Data Handling

| Data type | Handling |
|---|---|
| Email addresses | Hashed (SHA-256) before storage, never plaintext |
| Phone numbers (if encountered) | Extracted, hashed, flagged as PII, never displayed |
| Bank account / UPI IDs (if encountered) | Hashed, flagged, never displayed |
| Aadhaar / PAN (if encountered) | Auto-redacted, alert user, never stored |
| Photos in resumes | Optional, encrypted at rest, user can delete |

---

## 🔄 Ingestion Strategy (how data flows in)

### Daily Cron: cybercrime.gov.in Scraper

```python
# cybercrime_runner.py (runs 03:00 IST daily)
async def scrape_cybercrime_gov_in():
    """
    Fetches new public scam reports from cybercrime.gov.in.
    Parses for: report_date, city, scam_type, brief_description.
    Writes to: Supabase wound_pins (with consent placeholder) + Cognee L1.
    """
    reports = await fetch_reports_since(last_run_timestamp)
    for report in reports:
        # Parse structured fields
        parsed = extract_scam_entities(report.text)
        # Match against existing archetypes in Cognee L1
        archetype = await cognee.match_archetype(parsed)
        # Write to Cognee L1 (knowledge graph update)
        await cognee.add_archetype_evidence(archetype, parsed)
        # Write anonymized scar to Supabase (no consent needed - public source)
        await supabase.insert_wound_pin(
            location=parsed.geo,
            archetype=archetype,
            anonymized_story=parsed.brief,
            consent_verified=True,  # public source
        )
```

### Hourly Cron: r/IndianJobs Monitor

```python
# reddit_runner.py (runs every hour)
async def monitor_r_indian_jobs():
    """
    Streams new posts + comments from r/IndianJobs.
    Filters for scam-pattern keywords.
    Extracts: sender_domain, claimed_brand, urgency_phrases.
    """
    subreddit = await reddit.subreddit("IndianJobs")
    async for post in subreddit.stream.submissions():
        if matches_scam_pattern(post.title + post.selftext):
            # Extract entities
            entities = extract_offer_entities(post.selftext)
            # Check against Cognee L1 for known archetypes
            archetype = await cognee.match_archetype(entities)
            if archetype.match_confidence > 0.7:
                # Update archetype stats
                await cognee.increment_archetype_report(archetype)
```

### On-Demand: WHOIS + LinkedIn + MCA21

```python
# whois_service.py
async def verify_domain(domain: str) -> VerificationResult:
    """
    Performs WHOIS lookup + pattern matching.
    Returns: registration_date, registrar, lookalike_match, prior_reports_count.
    """
    whois_data = await python_whois.whois(domain)
    # Cross-check Cognee L1 for prior reports of this domain
    prior_reports = await cognee.query(
        "Find all reports mentioning sender_domain",
        target=domain
    )
    # Pattern match: is this a lookalike of a known brand?
    lookalike_match = detect_lookalike(domain, known_brand_domains)
    return VerificationResult(
        domain=domain,
        registered_date=whois_data.creation_date,
        registrar=whois_data.registrar,
        age_days=(now() - whois_data.creation_date).days,
        lookalike_of=lookalike_match,
        prior_reports_count=len(prior_reports),
    )
```

---

## 🛡️ Fallback Strategy (when data sources fail)

| Source | Failure mode | Fallback | User-facing message |
|---|---|---|---|
| cybercrime.gov.in blocked | HTTP 403/timeout | Use NCRP PDF + Reddit r/IndianJobs only | "Using community-reported data; official stats delayed" |
| Reddit API rate-limited | 429 response | Skip to next cron cycle, cache last 6h | "Wound Map data refreshed 6h ago" |
| WHOIS rate-limited | 429 / timeout | Use DNS-based age approximation (domain age via DNS records) | "Domain age estimated via DNS; full WHOIS unavailable" |
| LinkedIn rate-limited | 429 / auth required | Fuzzy name match against public LinkedIn search only | "Could not verify recruiter LinkedIn profile" |
| MCA21 down | 503 response | Return "verification pending" with manual check link | "MCA21 temporarily unavailable; manual check at mca.gov.in" |
| Gmail OAuth revoked | Token expired | Switch to manual paste mode | "Gmail access revoked; paste offers manually to continue" |
| Cognee unavailable | Health check fail | Local SQLite-backed graph cache (7d rolling) | "Memory temporarily degraded; using local cache" |

**Every fallback has a `mock | live | cached` mode toggle for demo safety.**

---

## 📏 Data Quality Standards

### Validation Rules (enforced at write time)

```python
# ScamArchetype validation
def validate_archetype(archetype: dict) -> bool:
    assert archetype["name"] in SAFE_TEXT_PATTERN  # no injection
    assert archetype["first_seen"] <= now()
    assert archetype["report_volume_7d"] >= 0
    assert archetype["active_status"] in [True, False]
    return True

# WoundMapScar validation
def validate_scar(scar: dict) -> bool:
    assert scar["lat"] in [-90, 90]
    assert scar["lng"] in [-180, 180]
    assert scar["anonymized_story"] in SAFE_TEXT_PATTERN
    assert scar["consent_verified"] is True  # required for public map
    return True

# VerificationResult validation
def validate_verification(result: dict) -> bool:
    assert 0 <= result["confidence"] <= 100
    assert result["verdict"] in ["VERIFIED", "IMPERSONATION", "INCONCLUSIVE"]
    assert all_evidence_sources_cited(result["evidence"])
    return True
```

### Deduplication Strategy

- **Offer text:** SHA-256 hash → if hash already in Cognee L3, increment prior_report_count instead of creating new encounter
- **Sender domain:** If domain already exists, append new WHOIS data with timestamp (immutable history)
- **Wound map pin:** If similar story + same geo + same archetype within 7 days, cluster instead of duplicate pin

---

## 📊 Data Volume Estimates (for capacity planning)

| Store | Volume (1k users, 30 days) | Growth rate |
|---|---|---|
| SQLite verifications table | 5,000 rows (~500KB) | ~170 rows/day |
| SQLite wound_score_history | 1,000 rows (~100KB) | ~33 rows/day |
| Cognee L1 (global graph) | ~10MB, ~500 archetype nodes | ~10 new archetypes/month |
| Cognee L2 (per-user behavior) | ~500KB/user × 1k users = 500MB | ~17KB/user/day |
| Cognee L3 (per-user scar ledger) | ~200KB/user × 1k users = 200MB | ~7KB/user/day |
| Supabase wound_pins | ~50,000 rows (5 years worth) | ~50 pins/day |
| Supabase brand_alerts | ~500 rows | ~15 alerts/week |

**For 14-day MVP: <10GB total. Fits on any laptop + free Cognee tier + free Supabase tier.**

---

## 🎯 Demo Data Seeding Strategy

For the hackathon, you need **realistic-looking but pre-built data** so the demo doesn't depend on real-time scraping.

### Pre-built Demo Assets

```
demo_data/
├── archetypes.json                    # 12 archetypes with full graph
├── bangalore_wound_pins.geojson       # 47 pins, realistic stories
├── fake_tcs_hr_offer.txt              # the demo verification input
├── real_tcs_hr_offer.txt              # for the diff comparison
├── sample_resumes/                    # 3 sample PDFs for wound test demo
│   ├── fresher_btech_2025.pdf
│   ├── lateral_3yr_experience.pdf
│   └── career_switch_mba.pdf
├── sample_gmail_exports/              # mock 30-day job-search history
│   └── user_demo_gmail.json
└── brand_victim_counters.json         # pre-loaded TCS, Infosys, Wipro counts
```

### Seeding Script

```python
# seed_demo_data.py (run once before demo day)
async def seed_demo():
    """Load all demo data into Cognee + Supabase + SQLite."""
    # Layer 1: Load 12 archetypes into Cognee
    for archetype in load_json("demo_data/archetypes.json"):
        await cognee.add_node(ScamArchetype(**archetype))

    # Wound Map: Load 47 Bangalore pins into Supabase
    pins = load_geojson("demo_data/bangalore_wound_pins.geojson")
    for pin in pins["features"]:
        await supabase.insert_wound_pin(**pin["properties"])

    # Brand-victim counters: Pre-load aggregate stats
    counters = load_json("demo_data/brand_victim_counters.json")
    for brand, data in counters.items():
        await sqlite.upsert_brand_counter(brand, **data)

    # Demo user: Pre-populate Layer 2 + Layer 3 for one demo account
    await seed_demo_user_behavior()
    await seed_demo_user_scar_ledger()
```

---

**Data plan is locked. Privacy is non-negotiable. Demo data is pre-seeded. We ship ethically.**