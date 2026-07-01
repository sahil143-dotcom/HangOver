# 🪞 Impersonation Ledger

> **"Every year, fraudsters impersonate TCS, Infosys, Wipro, Cognizant, and 200+ placement agencies — stealing not just money, but *futures* from job-seekers and *brand trust* from the companies being impersonated. We built the first Impersonation Ledger. We verify if 'TCS HR Rajesh Kumar' is REALLY TCS HR. We protect the seeker, alert the brand, and surface the counterfeiter. Other tools block scams. We end impersonation."**

---

## 📂 Document Index

This is the complete project documentation. Every file is self-contained — read any one without reading the rest.

| # | File | What's in it |
|---|------|-------------|
| 00 | **README.md** *(you are here)* | Project overview, pitch line, document index, quickstart |
| 01 | [01-concept.md](01-concept.md) | The idea, the pivot, the USP, the novelty score, the 5 locked features |
| 02 | [02-architecture.md](02-architecture.md) | System layers, Cognee 3-layer memory, data flow, service boundaries |
| 03 | [03-data-plan.md](03-data-plan.md) | Data sources, schema, ethics, consent, fallback strategy |
| 04 | [04-tech-stack.md](04-tech-stack.md) | Libraries, versions, code layout, environment setup |
| 05 | [05-mvp-build-plan.md](05-mvp-build-plan.md) | 14-day hour-by-hour build breakdown + risk register |
| 06 | [06-demo-script.md](06-demo-script.md) | The 90-second pitch, line by line, with stage directions |
| 07 | [07-pitch-deck.md](07-pitch-deck.md) | Backup slides + speaker notes for the full pitch |
| 08 | [08-risks-and-answers.md](08-risks-and-answers.md) | Pre-loaded Q&A defenses for the 12 hardest judge questions |
| 09 | [09-future-roadmap.md](09-future-roadmap.md) | Post-hackathon scaling plan + monetization paths |
| 10 | [10-judging-alignment.md](10-judging-alignment.md) | Cognee use-case mapping + win angles + scoring matrix |

---

## 🎯 The One-Line Pitch

> **"Other apps tell you 'this is fake.' We make you *unfakeable*."**

---

## 🩸 The Wound (why this exists)

In 2025-2026, Indian job-seekers face an explosion of **brand impersonation fraud**:

- **Fake offers** from counterfeit "TCS HR" / "Infosys recruiter" emails using look-alike domains (`tcs-careers[.]in`, `infosys-hrdesk[.]com`)
- **Fake placement agencies** registered as shell companies in Regus virtual offices, charging ₹5,000–₹25,000 "registration fees" for jobs that don't exist
- **Fake recruiter LinkedIn profiles** with stolen photos, fabricated work histories, and 500+ connection requests to desperate freshers
- **Fake interview rounds** on Telegram / WhatsApp, where the "HR" asks for a refundable "training deposit"

The victims are not naive — they are *desperate*. They want the brand so badly they ignore the red flags. The impersonation is so polished that even careful seekers get fooled.

**Nobody is building for the impersonation topology.** Most anti-scam tools treat it as generic fraud. We treat it as **identity theft of brands + futures**.

---

## 🏗️ What This Product Does (5 locked features)

1. **Resume Wound Test** — Upload resume + 30 days of Gmail → get a vulnerability score showing *how* scammers are targeting you specifically
2. **Brand-Verification Engine** — Paste any recruiter message → verify if "TCS HR Rajesh Kumar" is REALLY TCS HR (domain WHOIS, LinkedIn cross-check, prior-reports fingerprint)
3. **Placement Agency Forensics** — Paste agency name → surface MCA21 status, address reality, owner LinkedIn, prior cybercrime reports, estimated victim count
4. **Wound Map** — Live heatmap of impersonation reports by city + week + archetype (Bangalore, last 7 days, TCS-bait = 47 reports)
5. **Weekly Scar Letter** — Sunday digest: "You saw 11 offers. Rejected 9. Targeted 3x by TCS impersonation. Streak: 23 days." + brand-side alert counter

---

## 🧠 Why Cognee (the structural reason this wins)

We use **Cognee as 3-layer memory** — the only tool that compounds user-by-user:

| Layer | Cognee Use-Case | What it stores |
|---|---|---|
| **Layer 1: Global Impersonation Knowledge Graph** | #02 Research & Knowledge Copilots | Scam archetypes, tactics, sender domains, target demographics, geographic spread — ingested from cybercrime.gov.in, NCRP, RBI advisories, Reddit r/IndianJobs archives |
| **Layer 2: User Behavior Signature** | #03 Never-Forget Workflows | Per-user behavior events (reply speed, click patterns, vulnerability markers) from Gmail/LinkedIn OAuth — compounds with every session |
| **Layer 3: Personal Scar Ledger** | #05 Support & Customer Memory + #06 Learning & Tutoring | Every encounter, decision, scar, and lesson — append-only, signed, cyber-cell admissible |

**Without Cognee, this is just another LLM-with-RAG. With Cognee, it's a living memory of Indian labor exploitation — and every user contributes to and learns from the collective graph.**

---

## ⚙️ Quick Architecture Snapshot

```
┌─────────────────────────────────────────────────────────┐
│  Frontend (Next.js 16 + React 19 + TypeScript)         │
│  ─────────────────────────────────────────────────────  │
│  • Resume Upload UI    • Brand-Verification UI          │
│  • Wound Map (PostGIS) • Weekly Letter Viewer           │
│  • TanStack Query polling (append-only event log)       │
└─────────────────────────────────────────────────────────┘
                          ↓ HTTPS / JSON
┌─────────────────────────────────────────────────────────┐
│  Backend (FastAPI + Python 3.12 + SQLAlchemy + SQLite)  │
│  ─────────────────────────────────────────────────────  │
│  • /verify_recruiter    • /verify_agency                │
│  • /wound_score         • /scar_letter                  │
│  • /ingest_reddit       • /ingest_cybercrime            │
└─────────────────────────────────────────────────────────┘
                ↓                      ↓
┌────────────────────────┐  ┌────────────────────────────┐
│  Cognee (3-layer memory)│  │  Supabase (collective)     │
│  ─────────────────────  │  │  ────────────────────────  │
│  L1: Global Graph       │  │  • Wound Map (PostGIS)     │
│  L2: User Behavior      │  │  • Anonymized scar feed    │
│  L3: Scar Ledger        │  │  • Brand-victim counters   │
└────────────────────────┘  └────────────────────────────┘
                ↓
┌─────────────────────────────────────────────────────────┐
│  Data Ingestion Layer (cron + Pub/Sub)                  │
│  ─────────────────────────────────────────────────────  │
│  • cybercrime.gov.in scraper (daily)                    │
│  • r/IndianJobs monitor (hourly)                        │
│  • RBI advisory fetcher (weekly)                        │
│  • WHOIS lookups (per-verification)                     │
│  • LinkedIn cross-check (per-verification)              │
└─────────────────────────────────────────────────────────┘
```

Full architecture: [02-architecture.md](02-architecture.md)

---

## 🛠️ Quickstart (when you start building)

```bash
# Clone & setup
cd "C:/Users/sahil/Documents/impersonation-ledger/"
git init
python -m venv .venv && source .venv/bin/activate  # or .venv\Scripts\activate on Windows

# Install (see 04-tech-stack.md for full list)
pip install fastapi uvicorn sqlalchemy sqlite3 cognee \
            praw beautifulsoup4 python-whois pydantic

# Frontend
npx create-next-app@latest frontend --typescript --tailwind

# Run dev
uvicorn app.main:app --reload  # backend
npm run dev                    # frontend
```

Detailed setup: [04-tech-stack.md](04-tech-stack.md)

---

## 📅 Build Timeline

**14 days from zero to demo-ready.** Hour-by-hour breakdown: [05-mvp-build-plan.md](05-mvp-build-plan.md)

| Day | Milestone |
|---|---|
| 1–2  | Data layer: scrape 12+ months of r/IndianJobs + cybercrime.gov.in, populate Layer 1 graph |
| 3–4  | Backend: WHOIS, LinkedIn cross-check, MCA21 fetcher, scoring engine |
| 5–6  | Cognee integration: Layer 1 ingestion, Layer 2/3 schema, fallback to local memory |
| 7–8  | Frontend: Resume Wound Test, Brand-Verification UI, Forensics Diff |
| 9–10 | Wound Map (PostGIS heatmap) + Weekly Scar Letter generator |
| 11–12 | Polish, demo data seeding (47 fake-but-realistic reports), mock-mode toggle |
| 13    | Rehearsal, judge-question dry-run, edge cases |
| 14    | **Demo day** |

---

## 🏆 The Win Angles (judge-grabbing one-liners)

1. **"Other apps tell you 'this is fake.' We make you unfakeable."**
2. **"47 people in Bangalore lost money to Telegram crypto recruiters this week. Here's the map."**
3. **"Your pattern matches the scammer's preferred victim profile. Here's how you got vaccinated."**
4. **"We're not detecting scams. We're ending impersonation."**
5. **"TCS's brand is being stolen 47 times this month. We just told them."**

---

## 🤝 How To Use This Folder

- **Pitching?** Read [06-demo-script.md](06-demo-script.md) first, then [07-pitch-deck.md](07-pitch-deck.md)
- **Building?** Read [04-tech-stack.md](04-tech-stack.md), then [05-mvp-build-plan.md](05-mvp-build-plan.md)
- **Defending Q&A?** Read [08-risks-and-answers.md](08-risks-and-answers.md)
- **Scaling later?** Read [09-future-roadmap.md](09-future-roadmap.md)
- **Curious about why this wins?** Read [10-judging-alignment.md](10-judging-alignment.md)

---

## 🌱 Origin

Built by **sahil** — winner of NativelyAI international hackathon ($1000, two tracks) for **Tendril**. Same execution DNA, new wound.

This project follows the **Tendril-doc pattern**: multiple self-contained `.md` files split by concern, not one giant blob. Every file cites the architecture decisions it depends on.

---

**The wound is named. The architecture is locked. We ship.**