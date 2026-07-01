# 05 — MVP Build Plan: 14 Days, Hour-by-Hour

## 🎯 Build Philosophy

> **Spec-driven, not vibe-coded. Every hour earns its place. The spine ships first; the demo UI wraps the spine last. Day 14 is demo day — every prior day is prep.**

Same execution discipline as Tendril: dense hours, sharp milestones, auditable spec trail in `kiro/`.

---

## 📅 14-Day Timeline Overview

| Days | Phase | Output |
|---|---|---|
| **1–2** | Foundation | Data layer: 12+ months r/IndianJobs + cybercrime.gov.in scraped into Cognee L1 |
| **3–4** | Backend Core | WHOIS, LinkedIn cross-check, MCA21 fetcher, scoring engine |
| **5–6** | Cognee Integration | L1 ingestion pipeline, L2/L3 schema, fallback to local cache |
| **7–8** | Frontend Core | Resume Wound Test, Brand-Verification UI, Forensics Diff |
| **9–10** | Wound Map + Scar Letter | PostGIS heatmap, weekly letter generator, brand-victim counter |
| **11–12** | Polish + Demo Seeding | Mock data (47 pins, 12 archetypes, demo user), UI polish |
| **13** | Rehearsal | Demo dry-run, Q&A dry-run, edge cases, judge-question prep |
| **14** | **DEMO DAY** | 90-second pitch, full feature showcase, judge Q&A |

---

## 📆 Day 1–2: Foundation (the data spine)

### Day 1 (8 hours) — Reddit Backfill

| Hour | Task | Deliverable |
|---|---|---|
| 1 | Setup repo, .env, dependencies, FastAPI skeleton | `/health` returns 200 |
| 2 | Setup `kiro/` folder structure + 5 spec docs | `kiro/01-product-spec.md` written |
| 3 | PRAW integration, r/IndianJobs API client | `reddit_client.py` with mocked + live modes |
| 4 | Backfill 12 months of r/IndianJobs (top 500 posts/week) | `data/raw_reddit_2025.json` (~5000 posts) |
| 5 | Parse posts → extract offer entities (regex + GPT-4o-mini) | `data/parsed_offers.json` (~1500 offers) |
| 6 | First-pass archetype classification (cluster similar offers) | `data/archetypes_v1.json` (8-12 archetypes) |
| 7 | Cognee L1 schema setup + first ingestion | `cognee/layer1_global.py` writes first nodes |
| 8 | End-of-day review: are archetypes sensible? Tune prompts. | 12 final archetypes locked |

**End-of-day demo:** "Show me the 12 most common impersonation archetypes on r/IndianJobs."

### Day 2 (8 hours) — Cybercrime.gov.in + NCRP

| Hour | Task | Deliverable |
|---|---|---|
| 1 | BeautifulSoup scraper for cybercrime.gov.in public reports | `cybercrime_scraper.py` |
| 2 | Parse reports → extract city, scam_type, brief_story | `data/cybercrime_reports_30d.json` |
| 3 | Geo-code cities → lat/lng (pgeocode) | `data/cybercrime_geo.json` |
| 4 | Download + parse NCRP annual reports (PDFs) | `data/ncrp_2024_2025.json` (aggregate stats) |
| 5 | Cross-reference Reddit archetypes with cybercrime data | Archetypes enriched with official numbers |
| 6 | Cognee L1 re-sync with combined data | Knowledge graph now has 12 archetypes + 5000+ evidence points |
| 7 | Sanity tests: "Query: most active archetype in Bangalore" works | `test_cognee_layer1.py` passes |
| 8 | Mid-build review + write `kiro/02-architecture-decisions.md` | Architecture decisions documented |

**End-of-day demo:** "Show me Bangalore's top 5 impersonation archetypes in the last 30 days."

---

## 📆 Day 3–4: Backend Core (the verification engine)

### Day 3 (8 hours) — WHOIS + LinkedIn Cross-Check

| Hour | Task | Deliverable |
|---|---|---|
| 1 | `whois_service.py` with mock/live/cached modes | First WHOIS lookup works |
| 2 | RDAP fallback (modern WHOIS protocol) | Auto-fallback works |
| 3 | Domain lookalike detector (Levenshtein + known brands list) | `detect_lookalike("tcs-hrdesk.com") → "tcs.com"` |
| 4 | LinkedIn public search (`linkedin-api`, rate-limit aware) | `linkedin_crosscheck.py` |
| 5 | Fuzzy name matcher (handles "Rajesh K." vs "Rajesh Kumar") | Match score 0-100 |
| 6 | First version of `pattern_matcher.py` (hash + archetype match) | Match within 100ms |
| 7 | Wire all 3 services into `/verify_recruiter` API route | API returns full verification JSON |
| 8 | Tests: 30 unit tests for WHOIS + LinkedIn + pattern matcher | All pass |

**End-of-day demo:** "Verify this fake TCS HR message." Returns: "94% impersonation, WHOIS age 5 days, no LinkedIn match."

### Day 4 (8 hours) — MCA21 + Scoring Engine

| Hour | Task | Deliverable |
|---|---|---|
| 1 | MCA21 CIN lookup (web scrape, public) | `mca21_service.py` |
| 2 | Address verification (detect Regus/WeWork virtual offices) | `is_virtual_office(addr) → bool` |
| 3 | Owner LinkedIn lookup (fuzzy match by director name) | Cross-references MCA21 directors with LinkedIn |
| 4 | Cybercrime.gov.in complaint history search | Returns prior reports count for agency name |
| 5 | `scoring_engine.py` (deterministic, no LLM) | Composite score: WHOIS(30) + LinkedIn(30) + pattern(40) |
| 6 | `/verify_agency` API route wired | Full agency verification works |
| 7 | Golden output tests: fake TCS offer must score exactly 94 | `test_scoring_engine.py` passes 18 tests |
| 8 | End-of-day review + risk register update | `kiro/06-risk-register.md` started |

**End-of-day demo:** "Verify SkillBridge Placements Pvt Ltd." Returns: "HIGH RISK, no CIN, virtual office, 3 prior complaints, est. 80-120 victims."

---

## 📆 Day 5–6: Cognee Integration (the memory spine)

### Day 5 (8 hours) — Layer 1 + Layer 2

| Hour | Task | Deliverable |
|---|---|---|
| 1 | Cognee setup + tenant config | `cognee/__init__.py` with auth |
| 2 | `layer1_global.py` — ingestion pipeline | Auto-ingests cybercrime + Reddit + NCRP daily |
| 3 | `layer1_global.py` — query helpers | `query_archetypes(city, days, role)` |
| 4 | `layer2_behavior.py` — schema + node types | BehaviorEvent, VulnerabilityMarker, BehaviorSignature |
| 5 | Gmail OAuth integration (scoped `gmail.readonly`) | User can connect Gmail |
| 6 | Email filter: only job-search patterns | Filters out personal emails automatically |
| 7 | Behavior event extractor (writes to L2) | First behavior signature computed |
| 8 | Tests: 26 tests across L1 + L2 | All pass |

**End-of-day demo:** "Connect Gmail, show behavior signature after 5 mock emails." Returns: 73/100 vulnerability, urgency_response_rate 78%.

### Day 6 (8 hours) — Layer 3 + Fallback

| Hour | Task | Deliverable |
|---|---|---|
| 1 | `layer3_scar_ledger.py` — schema + node types | Encounter, Scar, Receipt, LessonLearned |
| 2 | Ed25519 receipt signing | User decisions become signed evidence |
| 3 | Consent-aware scar logging | Consent prompt → Cognee write only if consented |
| 4 | `fallback_cache.py` — SQLite-backed when Cognee down | Graceful degradation works |
| 5 | Cognee health check + auto-failover | Service switches modes seamlessly |
| 6 | `wound_score.py` API route — full resume wound test | Returns composite score in <2s |
| 7 | Tests: 26 tests across L3 + fallback | All pass |
| 8 | Mid-build review + demo rehearsal prep | `kiro/05-demo-flow-spec.md` written |

**End-of-day demo:** "Upload resume, connect Gmail, get wound score." Full 30-second test passes.

---

## 📆 Day 7–8: Frontend Core (the demo surface)

### Day 7 (8 hours) — Resume Wound Test UI

| Hour | Task | Deliverable |
|---|---|---|
| 1 | Next.js 16 + Tailwind setup, App Router structure | Landing page renders |
| 2 | TanStack Query setup, API client typed | API calls work |
| 3 | `/wound-test` page — resume upload UI | Drag-drop PDF works |
| 4 | Gmail connect button + OAuth flow | OAuth redirect works |
| 5 | Wound Score Card component | Sub-scores render with color coding |
| 6 | Archetype recommendations component | "Primary archetypes targeting you" list |
| 7 | Loading states, error handling, mock-mode toggle | Polished UX |
| 8 | End-of-day review + screenshot for pitch deck | Screenshot taken for slide 3 |

**End-of-day demo:** Live wound test from upload to score in 30 seconds.

### Day 8 (8 hours) — Brand-Verification + Forensics Diff

| Hour | Task | Deliverable |
|---|---|---|
| 1 | `/verify/recruiter` page — paste offer UI | Textarea + submit |
| 2 | Verification result component (verdict, confidence, evidence) | Renders structured output |
| 3 | `ForensicsDiff.tsx` — side-by-side fake vs real | Diff view with red/green highlights |
| 4 | Pre-build demo comparison (fake TCS HR vs real TCS HR) | Demo asset ready |
| 5 | `/verify/agency` page — agency forensics UI | Form + result card |
| 6 | Agency forensics card with CIN, address, complaints | All evidence rendered |
| 7 | Cross-linking between features (wound test → verify) | Click "see archetype" → verify recruiter |
| 8 | End-of-day review + frontend test suite | 20+ component tests pass |

**End-of-day demo:** "Paste fake TCS HR message → forensics diff appears → 94% impersonation verdict."

---

## 📆 Day 9–10: Wound Map + Scar Letter (the retention spine)

### Day 9 (8 hours) — Wound Map

| Hour | Task | Deliverable |
|---|---|---|
| 1 | Supabase setup + PostGIS schema | `wound_pins` table ready |
| 2 | Seed 47 Bangalore pins (realistic, anonymized stories) | `seed_demo_data.py` populates map |
| 3 | Leaflet + react-leaflet integration | Map renders |
| 4 | Pin clustering + click-to-expand story | Pin interactions work |
| 5 | Filter UI (city, days, archetype) | Default = Bangalore, 7d, TCS |
| 6 | Stats sidebar (total reports, top domains, trend) | Live stats render |
| 7 | `/wound-map/page.tsx` integration | Page complete |
| 8 | End-of-day review + map screenshot | Screenshot for pitch deck slide 5 |

**End-of-day demo:** "Open wound map, see 47 Bangalore pins glowing red, click one, read anonymized scar story."

### Day 10 (8 hours) — Weekly Scar Letter + Brand-Victim Counter

| Hour | Task | Deliverable |
|---|---|---|
| 1 | `scar_letter_gen.py` — composes weekly digest | Generates markdown from user data |
| 2 | `/scar-letter` page — in-app digest view | Letter renders with proper markdown |
| 3 | SendGrid integration for email delivery | Test email sends successfully |
| 4 | `weekly_letter_runner.py` (Sunday 9pm cron) | Background job scheduled |
| 5 | `BrandVictimCounter.tsx` component | Counter widget renders on brand pages |
| 6 | Brand-victim alert webhook (logs to Supabase) | Outbound alert log works |
| 7 | Letter history page (past 4 weeks) | Archive view works |
| 8 | End-of-day review + letter screenshot | Screenshot for pitch deck slide 6 |

**End-of-day demo:** "View demo user's last 4 weekly letters, see consistent engagement hook."

---

## 📆 Day 11–12: Polish + Demo Seeding (the demo-day prep)

### Day 11 (8 hours) — Demo Data Seeding

| Hour | Task | Deliverable |
|---|---|---|
| 1 | Create 3 sample resume PDFs (fresher, lateral, career-switch) | `demo_data/sample_resumes/` ready |
| 2 | Create mock Gmail export JSON (30 days job-search history) | `demo_data/sample_gmail_exports/` ready |
| 3 | Refine 47 Bangalore wound pins (anonymized but realistic) | GeoJSON polished |
| 4 | Pre-build 5 verification demos (TCS, Infosys, Wipro, Razorpay, Flipkart) | Each with fake+real comparison |
| 5 | Seed demo user with 12 weeks of scars + letters | Demo user fully populated |
| 6 | Brand-victim counters pre-loaded | TCS=47, Infosys=38, Wipro=29, etc. |
| 7 | Run full demo flow 5x end-to-end | No crashes, no hangs |
| 8 | Document demo flow + backup paths | `kiro/05-demo-flow-spec.md` finalized |

### Day 12 (8 hours) — UI Polish

| Hour | Task | Deliverable |
|---|---|---|
| 1 | Loading states + skeletons | All pages feel snappy |
| 2 | Error states + retry buttons | Graceful failures |
| 3 | Empty states with helpful copy | "No scars yet? Connect Gmail to start" |
| 4 | Mobile responsiveness check | Works on phone (judges use phones) |
| 5 | Accessibility pass (keyboard nav, screen reader) | Basic a11y compliance |
| 6 | Final code cleanup + remove dead code | Production-ready |
| 7 | Run all 150+ tests one final time | 100% pass rate |
| 8 | Write `kiro/04-test-coverage-map.md` | Spec trail complete |

---

## 📆 Day 13: Rehearsal Day (the dry-run)

### Schedule

| Time | Activity |
|---|---|
| **09:00–10:00** | Full demo dry-run #1 (timed, 90 seconds strict) |
| **10:00–11:00** | Q&A dry-run with teammate (use [08-risks-and-answers.md](08-risks-and-answers.md)) |
| **11:00–12:00** | Edge case testing — paste weird inputs, break it on purpose |
| **12:00–13:00** | Lunch + mental reset |
| **13:00–14:00** | Demo dry-run #2 (timed, with backup paths tested) |
| **14:00–15:00** | Mock-mode toggle test (DEMO_MODE=mock, all features still work) |
| **15:00–16:00** | Final code review + commit everything |
| **16:00–17:00** | Backup video recording (in case live demo fails) |
| **17:00–18:00** | Pitch deck final pass + speaker notes |

**End-of-day checklist:**
- [ ] Demo runs in 90 seconds
- [ ] Backup video recorded (2 min, complete flow)
- [ ] All 150+ tests pass
- [ ] Mock mode works for offline demo
- [ ] Q&A answers practiced for all 12 hard questions

---

## 📆 Day 14: DEMO DAY (the moment)

### Pre-Demo (T-2 hours)

| Time | Activity |
|---|---|
| **T-2h** | Pull latest code, run `git pull`, verify build |
| **T-1h** | Boot backend + frontend, verify `/health` 200 |
| **T-30m** | Seed demo data, verify wound map loads |
| **T-15m** | Run 1 quick demo to warm up |
| **T-5m** | Switch to `DEMO_MODE=cached` (offline-safe) |
| **T-0** | **PITCH.** |

### Demo Flow (90 seconds, see [06-demo-script.md](06-demo-script.md) for exact words)

| Seconds | What happens |
|---|---|
| 0–10 | Opening line: "Other apps tell you 'this is fake.' We make you *unfakeable*." |
| 10–25 | Resume Wound Test: paste demo resume → 73/100 vulnerability score appears |
| 25–45 | Brand-Verification: paste fake TCS HR → forensics diff shows 94% impersonation |
| 45–65 | Wound Map: Bangalore glows with 47 pins, click one → anonymized scar |
| 65–80 | Weekly Scar Letter: demo user's last 4 letters, consistent retention |
| 80–90 | Closing: "TCS's brand is being stolen 47 times this month. We just told them." |

### Post-Demo Q&A (5-10 minutes)

Pull from [08-risks-and-answers.md](08-risks-and-answers.md). The 12 hardest judge questions, pre-rehearsed.

---

## 🚨 Risk Register (the things that will go wrong)

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| **Cognee Cloud down on demo day** | Medium | Critical | `DEMO_MODE=cached` + local SQLite fallback pre-tested |
| **WHOIS rate-limited during demo** | High | Medium | Pre-cache all demo WHOIS results 24h before |
| **Gmail OAuth flow fails on stage** | Medium | Critical | Demo data uses mock Gmail export, not live OAuth |
| **Judge asks about scaling beyond India** | High | Low | Pre-rehearsed answer: "India-first because the wound is here; expansion is data-source switch, not rewrite" |
| **Judge challenges privacy ("you're reading emails")** | High | High | Pre-rehearsed answer: "We never read email bodies. Only structured behavior events. Consent screen shown. DPDP-compliant." |
| **Internet drops mid-demo** | Medium | Critical | `DEMO_MODE=cached` runs fully offline |
| **Demo user data feels fake** | Medium | High | Seed with realistic anonymized stories (3 friends' consent + Reddit anonymization) |
| **Backend crashes on heavy query** | Low | Critical | Pre-warm Cognee queries 5 min before demo |
| **Frontend hydration error** | Low | High | Test on judge's browser (Chrome/Safari/Firefox) the morning of |
| **Time pressure (demo over 90s)** | High | Medium | Rehearse with timer 5+ times; backup video ready |
| **Judge asks "what if scammers use AI?"** | High | Medium | Pre-rehearsed: "Then they impersonate even better — and our forensic diff still catches WHOIS, LinkedIn, prior-reports. AI changes the bait, not the identity theft topology." |
| **No judge buys the "brand-side" angle** | Medium | Medium | Pivot in answer: "If only 5% of judges see the three-sided value, the two-sided seeker protection is still a complete product." |

---

## ✅ Daily Standup Template (use each morning)

```markdown
## Day N Standup — [Date]

### Yesterday
- ✅ [Completed task]
- ✅ [Completed task]

### Today
- 🎯 [Top priority]
- 🎯 [Second priority]
- 🎯 [Third priority]

### Blockers
- ⚠️ [Any blocker + mitigation]

### End-of-day demo
- [What I'll show at EOD to prove progress]
```

---

## 📊 Cumulative Progress Tracker

| Day | Backend LOC | Frontend LOC | Tests | Features Shipped |
|---|---|---|---|---|
| 1 | 200 | 0 | 5 | Data: Reddit backfill |
| 2 | 400 | 0 | 12 | Data: Cybercrime + NCRP |
| 3 | 700 | 0 | 30 | Service: WHOIS + LinkedIn |
| 4 | 1000 | 0 | 48 | Service: MCA21 + Scoring |
| 5 | 1300 | 0 | 74 | Memory: L1 + L2 |
| 6 | 1600 | 100 | 100 | Memory: L3 + Fallback |
| 7 | 1800 | 400 | 110 | UI: Wound Test |
| 8 | 2000 | 700 | 120 | UI: Brand Verify |
| 9 | 2200 | 1000 | 130 | UI: Wound Map |
| 10 | 2400 | 1300 | 140 | UI: Scar Letter |
| 11 | 2500 | 1400 | 145 | Demo: Data seeded |
| 12 | 2600 | 1500 | 150 | Polish: UI clean |
| 13 | 2600 | 1500 | 150 | Rehearsal: Done |
| 14 | **DEMO** | **DEMO** | **150** | **5 features locked** |

---

**14 days. 150 tests. 5 features. 1 demo. Let's ship.**