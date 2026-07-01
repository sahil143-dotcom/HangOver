# 09 — Future Roadmap: Post-Hackathon Scaling Plan

## 🎯 Roadmap Philosophy

> **Hackathon ships the wound. Post-hackathon scales the cure. Three phases, three B2B wedges, one Cognee spine that doesn't change.**

Same execution discipline as Tendril post-hackathon: ship the demo first, then harden, then monetize.

---

## 📅 PHASE 1: MVP HARDENING (Months 1-2)

**Goal:** Convert the hackathon prototype into a production-ready, daily-use product for 1,000 active job-seekers.

### Engineering

| Task | Owner | Week |
|---|---|---|
| Migrate SQLite → PostgreSQL with PostGIS | Backend | 1-2 |
| Production Cognee Cloud deployment (with on-prem fallback) | Infra | 1-2 |
| Add error monitoring (Sentry) + uptime monitoring (BetterStack) | Infra | 1 |
| CI/CD pipeline (GitHub Actions → Vercel + Fly.io) | DevOps | 1 |
| Security audit (OAuth scopes, PII handling, rate limits) | Security | 3-4 |
| Load testing (10k concurrent scar letter sends) | QA | 4-6 |
| Mobile-responsive polish (60% of users are on phones) | Frontend | 2-4 |
| Hindi + Tamil scar letter generation (LLM prompts localized) | Backend | 4-6 |
| Email deliverability hardening (SPF, DKIM, DMARC) | Backend | 2 |
| Public API for verified placement agencies | Backend | 5-6 |

### Product

| Feature | Why | Week |
|---|---|---|
| **Telegram channel monitoring** | Most impersonation rings coordinate there now — highest-value ingestion source | 1-4 |
| **WhatsApp business verification** | Many "recruiters" reach out via WhatsApp; verify phone numbers via Truecaller-like fingerprinting | 3-6 |
| **Browser extension** | Right-click any LinkedIn profile → "Verify if this recruiter is real" | 4-8 |
| **Camera-scan resume wound test** | Mobile-first: snap a photo of any offer letter, get verification in 5 seconds | 4-8 |
| **Family plan** | Parents can monitor job-search scams targeting their kids (₹199/month for up to 5 seekers) | 6-8 |
| **Wound Map public dashboard** | Standalone URL: `impersonationledger.org/map` — civic signal, not just app feature | 6-8 |

### Growth

- **Public launch on Product Hunt** (target: top 5 of the day)
- **r/IndianJobs awareness post** (disclose what we built, ask for scar contributions)
- **Partnership with Naukri/Monster** (offer verified-recruiter badges to their recruiter clients)
- **Cybercell partnerships** (state-level cybercrime cells as design partners)

### Team

- **Hire #1:** Backend engineer (Cognee + FastAPI specialist)
- **Hire #2:** Data engineer (scraping + NCRP PDF parsing)
- **Hire #3:** Part-time policy advisor (India DPDP Act, cyber law)

### Funding target

- **₹50L–₹1Cr pre-seed** from Indian angels + cyber-focused VCs (YourNest, Ankur Capital, Axilor)
- **Use of funds:** 60% engineering, 20% data acquisition, 20% growth

---

## 📅 PHASE 2: BRAND WEDGE (Months 3-6)

**Goal:** Sign 5 paying brand-protection customers (TCS, Infosys, Wipro + 2 others). Generate ₹1Cr ARR.

### The Brand Partnership Model

**The wedge:** Brands already budget for brand protection (legal teams, phishing reports, fraud monitoring). We're the early warning system.

**Pricing tiers:**

| Tier | Price | What they get |
|---|---|---|
| **Starter** | ₹50,000/month | Daily impersonation alert digest, basic dashboard |
| **Growth** | ₹2L/month | Real-time webhook alerts, verified-recruiter badge, monthly strategy call |
| **Enterprise** | ₹5L/month | Custom integration, legal team workflow, brand-side Wound Map analytics, dedicated CSM |

**Conversion math:** 5 brands × ₹2L average = ₹10L/month = ₹1.2Cr ARR.

### What's in the brand dashboard

- **Impersonation volume by archetype** (which of their brand identities is being stolen)
- **Top sender domains** (WHOIS data + lifetime)
- **Geographic spread** (which cities, which pincodes)
- **Trend analysis** (rising / stable / declining)
- **Verified HR channel** (their public, verified contact info displayed to seekers)
- **Legal case packaging** (export-ready evidence bundle for cybercrime.gov.in filing)
- **Brand-victim counter** (the widget we showed in the demo)

### Sales motion

- **Direct outreach** to VP of Talent Acquisition at top 50 IT brands
- **Case study first:** "We caught 47 TCS impersonation reports in Bangalore last month — here's the data"
- **Land-and-expand:** Start with one brand's design partner, expand to all their recruitment channels

### Engineering

| Task | Owner | Month |
|---|---|---|
| Brand dashboard (separate Next.js app at `brands.impersonationledger.org`) | Frontend | 3 |
| Webhook delivery system (with retry, dead-letter queue) | Backend | 3 |
| Verified-recruiter badge issuance API | Backend | 3-4 |
| Legal case packaging (export to PDF with evidence chain) | Backend | 4-5 |
| Multi-tenant auth (brand_id partitioning) | Backend | 4 |
| SOC 2 Type I prep (for enterprise sales) | Security | 4-6 |

### Team

- **Hire #4:** Sales lead (B2B SaaS, brand partnerships experience)
- **Hire #5:** Customer success manager (for brand accounts)
- **Hire #6:** Frontend engineer (brand dashboard)
- **Hire #7:** Security engineer (SOC 2)

---

## 📅 PHASE 3: PLACEMENT AGENCY ECOSYSTEM (Months 6-12)

**Goal:** 500 verified placement agencies paying ₹5k/month = ₹2.5Cr ARR. Public verified-agency registry.

### The Verified Agency Model

**The problem:** 8,000+ shell placement agencies in India. Job-seekers can't tell real from fake.

**The solution:** Verified badge + fraud monitoring + trust score, visible in a public registry.

**Pricing:** ₹5,000/month per agency. Includes:
- Verified badge embeddable on their website
- Trust score (based on real-time scam report monitoring)
- Fraud alerts if their brand is being impersonated
- Job-seeker lead quality boost (verified agencies get priority placement)

**Why agencies will pay:** Differentiation in a sea of fraudsters. Job-seekers increasingly check for verification. This is the same dynamic as "verified" badges on Twitter/Instagram.

### Public Registry

`verified.impersonationledger.org` — search any agency, see:
- Trust score (0-100, updated weekly)
- MCA21 status
- Owner LinkedIn (if public)
- Prior complaints (cybercrime + consumer court)
- Years in operation
- Verified badge status

**Conversion math:** 500 agencies × ₹5k = ₹25L/month = ₹3Cr ARR.

### Engineering

| Task | Month |
|---|---|
| Public agency registry (search + detail pages) | 6-7 |
| Trust score algorithm (deterministic, auditable) | 6-7 |
| Badge issuance + revocation system | 7-8 |
| Agency onboarding flow (KYC, document upload) | 7-8 |
| Stripe billing integration | 8-9 |
| Multi-language support (Hindi, Tamil, Telugu, Bengali) | 9-12 |

### Team

- **Hire #8:** Growth lead (agency onboarding)
- **Hire #9:** Backend engineer (registry + billing)
- **Hire #10:** Content writer (regional languages)

---

## 📅 PHASE 4: GEOGRAPHIC EXPANSION (Year 2)

**Goal:** Same wound, different geography. Expand to Philippines, Indonesia, Vietnam, Nigeria.

### Why these markets

| Country | Similar wound | Why now |
|---|---|---|
| **Philippines** | BPO industry + massive impersonation of US/UK brands | English-speaking, IT-BPO economy similar to India |
| **Indonesia** | Rapid digital job market + weak brand protection | High smartphone penetration, growing IT sector |
| **Vietnam** | Manufacturing + IT outsourcing impersonation | Similar scam topology to India |
| **Nigeria** | Foreign-employment fraud (UK/US/Canada visa scams) | Different wound, same identity-theft topology |

### What changes vs what stays

| Stays the same | Changes |
|---|---|
| Cognee 3-layer memory spine | Localized data sources (cybercrime portals, job boards, fraud reports) |
| Forensics diff architecture | Localized brand list (TCS-equivalent in each country) |
| Wound Map + Scar Letter pattern | Localized language support |
| Three-sided protection model | Localized brand partnership sales motion |
| Scoring engine math | Localized LLM prompts + cultural tuning |

### Expansion playbook

For each new country:
1. **Month 1:** Hire local country lead (native speaker, fraud domain expertise)
2. **Month 2-3:** Data source mapping (equivalent of cybercrime.gov.in in that country)
3. **Month 4-5:** Brand partnership outreach (local IT services giants)
4. **Month 6:** Public launch with one design-partner brand
5. **Month 7-12:** Scale using Phase 1-3 playbook

### Funding

- **Series A target:** $3M–$5M from a global VC (lightspeed, sequoia india, accenture ventures)
- **Use of funds:** Geographic expansion (40%), engineering (30%), sales (20%), compliance (10%)

---

## 📊 3-YEAR FINANCIAL PROJECTION

| Year | Revenue | Costs | Net | ARR Growth |
|---|---|---|---|---|
| **Year 1** | ₹2Cr (Phase 1 brand wedge + agency beta) | ₹1.5Cr (team of 7) | +₹50L | — |
| **Year 2** | ₹8Cr (Phase 2 + 3 + Phase 1 country expansion) | ₹4Cr (team of 15) | +₹4Cr | 300% |
| **Year 3** | ₹25Cr (Phase 4 across 4 countries) | ₹10Cr (team of 35) | +₹15Cr | 213% |

**Path to Series B:** ₹25Cr ARR with 60%+ gross margin = Series B-ready by end of Year 3.

---

## 🎯 KEY METRICS TO TRACK (the dashboard we'd build for ourselves)

| Metric | Definition | Target (Year 1) |
|---|---|---|
| **Verified Seekers** | Monthly active job-seekers | 10,000 |
| **Verification Rate** | % of pasted offers marked IMPERSONATION | 35-45% |
| **Brand Counter Volume** | Reports sent to brands per month | 500+ |
| **Verified Agencies** | Placement agencies paying for badge | 500 |
| **Brand Customers** | B2B brand-protection contracts | 5 |
| **Scar Letter Open Rate** | % of weekly letters opened | >60% |
| **Wound Map Pin Growth** | New pins per week | >100 |
| **Time-to-Verification** | Median time from paste to verdict | <5 seconds |
| **Net Revenue Retention** | B2B brand accounts expanding | >120% |

---

## 🚨 RISKS & MITIGATIONS

| Risk | Mitigation |
|---|---|
| **Scammers adapt faster than detectors** | Cognee Layer 1 compounds; scar reports feed back into archetype detection within 24h |
| **Brands don't engage with alerts** | Start with design-partner brands; prove ROI in 90 days; expand from there |
| **Privacy regulator scrutiny (DPDP Act)** | Lead with consent framework; never store raw email bodies; offer full data export + erasure |
| **Telegram/WhatsApp monitor ToS violations** | Public-channel-only monitoring; never join private channels; partner with cyber cells for official access |
| **Geographic expansion too fast** | Hire local leads before scaling; prove one country before adding the next |
| **Team scaling faster than engineering** | Hire ops/CS before sales; quality control on agency verification before volume |

---

## 🌱 THE LONG-TERM VISION

> **The Impersonation Ledger becomes the global standard for identity verification in labor markets. Every job-seeker, every brand, every agency — verified or excluded. The wound doesn't disappear, but the cost of impersonation becomes prohibitive. We don't detect scams. We make impersonation unprofitable.**

That's the 10-year bet. The hackathon is Day 1.

---

**Roadmap is locked. Three phases. One Cognee spine. Geographic expansion as the wedge. We ship.**