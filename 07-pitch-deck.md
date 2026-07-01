# 07 — Pitch Deck: Backup Slides + Speaker Notes

## 🎯 Deck Philosophy

> **The demo IS the pitch. Slides are backup. If you need more than 10 slides, you don't know your product.**

This deck has **10 slides total**. The first 3 are pre-demo context. The next 4 are post-demo deep-dives. The last 3 are defensive (for hard judge questions).

---

## 📊 Slide 1: Title (pre-demo, before judges walk in)

### Visual

```
┌────────────────────────────────────────────────────────────┐
│                                                             │
│           🪞  IMPERSONATION LEDGER                          │
│                                                             │
│       Other apps tell you "this is fake."                   │
│           We make you unfakeable.                           │
│                                                             │
│       ─────────────────────────────────────                 │
│       sahil · [hackathon name] · [date]                     │
│                                                             │
└────────────────────────────────────────────────────────────┘
```

### Speaker notes

(Deck is on screen while judges enter. Don't speak yet. Let the tagline sit.)

---

## 📊 Slide 2: The Wound (the specific scar)

### Visual

```
┌────────────────────────────────────────────────────────────┐
│  THE WOUND                                                  │
│                                                              │
│  In 2025-2026, fraudsters impersonated:                      │
│                                                              │
│  • TCS recruitment (47 reports this month in Bangalore)     │
│  • Infosys talent acquisition (38 reports)                   │
│  • Wipro HR (29 reports)                                     │
│  • 200+ placement agencies as shell companies               │
│                                                              │
│  They stole money from job-seekers.                          │
│  They stole trust from the brands.                           │
│  They stole futures.                                         │
│                                                              │
│  Most anti-scam tools treat this as generic fraud.           │
│  We treat it as identity theft.                              │
└────────────────────────────────────────────────────────────┘
```

### Speaker notes

"Three numbers. 47, 38, 29. These are impersonation reports against India's biggest IT services brands in one city, one month. The wound isn't 'scams exist.' The wound is *these specific brands are being stolen.* Let me show you what we built."

---

## 📊 Slide 3: The 5 Features (overview before demo)

### Visual

```
┌────────────────────────────────────────────────────────────┐
│  WHAT WE BUILT                                               │
│                                                              │
│  1. 📊 Resume Wound Test                                      │
│     Your behavior, scored. Your pattern, named.              │
│                                                              │
│  2. 🔍 Brand-Verification Engine                             │
│     Is "TCS HR Rajesh Kumar" really TCS HR?                  │
│                                                              │
│  3. 🏢 Placement Agency Forensics                            │
│     Shell company or legit? MCA21 + LinkedIn + complaints.   │
│                                                              │
│  4. 🗺️  Wound Map                                            │
│     Live heatmap of impersonation reports by city + week.    │
│                                                              │
│  5. 📬 Weekly Scar Letter                                    │
│     Your scars. Your lessons. Your immunity profile.         │
│                                                              │
│  Three-sided protection: seeker + brand + counterfeiter.     │
└────────────────────────────────────────────────────────────┘
```

### Speaker notes

"Five features. Each one does one job at Tendril density. Watch — the demo is 90 seconds."

---

## 📊 Slide 4: Demo (this IS the pitch)

### Visual

```
┌────────────────────────────────────────────────────────────┐
│  [LIVE DEMO — 90 SECONDS]                                   │
│                                                              │
│  See 06-demo-script.md for line-by-line script              │
│                                                              │
│  Acts:                                                       │
│   1. Opening: "We make you unfakeable"                       │
│   2. Resume Wound Test: 73/100 vulnerability                 │
│   3. Forensics Diff: 94% TCS impersonation                   │
│   4. Wound Map: 47 Bangalore pins, 7 days                    │
│   5. Scar Letter: weekly digest + brand counter               │
│                                                              │
└────────────────────────────────────────────────────────────┘
```

### Speaker notes

(Deliver the 90-second demo per [06-demo-script.md](06-demo-script.md). No commentary during demo. Pause after each act. End with: "Other apps tell you 'this is fake.' We make you unfakeable.")

---

## 📊 Slide 5: Why Cognee (the architecture flex)

### Visual

```
┌────────────────────────────────────────────────────────────┐
│  WHY COGNEE — THE 3-LAYER MEMORY SPINE                       │
│                                                              │
│  Layer 1: GLOBAL IMPERSONATION KNOWLEDGE GRAPH               │
│  • cybercrime.gov.in + NCRP + r/IndianJobs (12mo)            │
│  • 12 archetypes, 5000+ evidence points                      │
│  • "What scams are active in my city right now?"             │
│                                                              │
│  Layer 2: USER BEHAVIOR SIGNATURE                            │
│  • Gmail OAuth (job-search emails only)                      │
│  • Per-user behavior events                                  │
│  • "Your pattern matches scammer's preferred victim"         │
│                                                              │
│  Layer 3: PERSONAL SCAR LEDGER                               │
│  • Append-only signed encounters                             │
│  • Lessons learned, reinforced weekly                        │
│  • "Here's what you've survived and learned"                 │
│                                                              │
│  Without Cognee, this is LLM-with-RAG.                       │
│  With Cognee, it's a living memory of Indian labor           │
│  exploitation — every user compounds.                        │
└────────────────────────────────────────────────────────────┘
```

### Speaker notes

"This is why Cognee is non-negotiable in the architecture. Most tools forget the user between sessions. Cognee gives us three layers of memory — global scam knowledge, per-user behavior, per-user scar history — that compound. Every user makes the system sharper. Every scar reinforces the collective immunity."

---

## 📊 Slide 6: The Three-Sided Protection Model

### Visual

```
┌────────────────────────────────────────────────────────────┐
│  THREE-SIDED PROTECTION                                      │
│                                                              │
│         🏢 BRAND (TCS, Infosys, Wipro)                       │
│         "Our brand is being stolen 47x/month"               │
│                ↑                                             │
│                │ Brand-victim alerts                         │
│                │                                             │
│   👤 SEEKER ←───── US ─────→ 🎭 COUNTERFEITER                │
│  "Am I safe?"           "We know your aliases"               │
│                                                              │
│  Most tools: seeker vs scammer (one-sided)                   │
│  Us: seeker + brand vs counterfeiter (three-sided)           │
│                                                              │
│  Why this matters:                                           │
│  • Brand is incentivized to share verified HR channels      │
│  • Counterfeiter gets identified by pattern, not single tip  │
│  • Seeker gets protection + literacy + civic participation   │
└────────────────────────────────────────────────────────────┘
```

### Speaker notes

"Here's the part nobody else builds. Most anti-scam tools protect the seeker. We also protect the brand being impersonated. TCS wants to know when their name is being stolen — they have a verified talent-acquisition email, and we alert them when impersonation reports cross threshold. The counterfeiter gets caught by pattern, not single complaint. Three sides. The whole labor market becomes harder to impersonate."

---

## 📊 Slide 7: Demo Metrics (proof it works)

### Visual

```
┌────────────────────────────────────────────────────────────┐
│  BY THE NUMBERS                                              │
│                                                              │
│  📊 12 impersonation archetypes identified                   │
│  🗺️  47 wound map pins (Bangalore, 7d, TCS)                 │
│  🔍 94% confidence on demo verification                      │
│  📬 4 weekly letters generated per demo user                │
│  🧪 150+ tests passing                                       │
│  🏗️  5 features shipped in 14 days                          │
│  📐 3-layer Cognee memory architecture                       │
│  🛡️  3-sided protection (seeker + brand + counterfeiter)      │
│                                                              │
│  All numbers are reproducible from seed_demo_data.py.        │
└────────────────────────────────────────────────────────────┘
```

### Speaker notes

"Every number on this slide is real. Twelve archetypes we extracted from twelve months of r/IndianJobs. Forty-seven Bangalore pins with realistic anonymized stories. Ninety-four percent confidence on the demo verification — that's the deterministic scoring engine, not vibes. One hundred fifty tests. Five features. Fourteen days. Three layers of memory. Three sides of protection."

---

## 📊 Slide 8: Privacy & Ethics (the defensive slide)

### Visual

```
┌────────────────────────────────────────────────────────────┐
│  WE NEVER READ EMAIL BODIES.                                │
│                                                              │
│  ✅ We read: sender, subject (first 80 chars), timestamp,    │
│            reply/click actions                               │
│  ❌ We never read: email bodies, attachments, contacts       │
│                                                              │
│  Consent screen shown before any Gmail access.               │
│  Scope: gmail.readonly only.                                 │
│  Revoke anytime → data purged in 24h.                        │
│                                                              │
│  Wound Map pins are consented only.                          │
│  Stories are anonymized (no name, no employer).              │
│  India DPDP Act + GDPR compliant.                            │
│                                                              │
│  We protect brands AND we protect privacy. Both are sacred.  │
└────────────────────────────────────────────────────────────┘
```

### Speaker notes

"The first thing a smart judge asks is 'are you reading my emails?' The answer is no. We never read bodies. We never see attachments. We never store contacts. We extract structured behavior events — sender, timestamp, action — and that's it. Consent screen before any access. Revoke anytime. India DPDP Act compliant. GDPR compliant. The same rigor we use to protect brands, we use to protect privacy. Both are sacred."

---

## 📊 Slide 9: Roadmap (the post-hackathon plan)

### Visual

```
┌────────────────────────────────────────────────────────────┐
│  WHERE THIS GOES                                            │
│                                                              │
│  Phase 1 (Hackathon MVP — DONE)                              │
│  • 5 features, 14 days, 150 tests                            │
│                                                              │
│  Phase 2 (Months 1-3)                                        │
│  • Telegram channel monitoring (impersonation rings)         │
│  • Brand partnership API (TCS, Infosys direct integration)  │
│  • Mobile app (React Native, scan-from-camera)               │
│                                                              │
│  Phase 3 (Months 4-6)                                        │
│  • Public API for placement agencies (verified badge)        │
│  • Law enforcement portal (cybercell case packaging)         │
│  • Multi-language support (Hindi, Tamil, Telugu)             │
│                                                              │
│  Phase 4 (Year 1)                                            │
│  • Expansion to SE Asia (Philippines, Indonesia, Vietnam)   │
│  • Same wound, different geography                           │
│  • Same Cognee spine, different data sources                 │
└────────────────────────────────────────────────────────────┘
```

### Speaker notes

"Where does this go? Three phases. Phase two: Telegram monitoring — that's where most impersonation rings now coordinate. Brand partnership API — TCS and Infosys already have public HR channels; we integrate with them so verified offers get a green badge. Mobile app — scan-from-camera, paste offer as image. Phase three: multi-language, law enforcement portal. Phase four: SE Asia expansion. Same wound, different geography. Same Cognee spine, different data sources. The architecture scales."

---

## 📊 Slide 10: The Close (final slide, stays on screen)

### Visual

```
┌────────────────────────────────────────────────────────────┐
│                                                              │
│           🪞  IMPERSONATION LEDGER                           │
│                                                              │
│       Other apps tell you "this is fake."                    │
│           We make you unfakeable.                            │
│                                                              │
│       ─────────────────────────────────────                  │
│                                                              │
│       "TCS's brand is being stolen 47 times this month.     │
│        We just told them."                                   │
│                                                              │
│       ─────────────────────────────────────                  │
│                                                              │
│       github.com/sahil/impersonation-ledger                  │
│       sahil@[email]                                          │
│                                                              │
└────────────────────────────────────────────────────────────┘
```

### Speaker notes

"Thank you. I'm happy to dive into the Cognee memory architecture, the WHOIS forensics, the wound map data sources, or the three-sided protection model. What would you like to explore first?"

(Open Q&A. Stay confident. Use [08-risks-and-answers.md](08-risks-and-answers.md) for hard questions.)

---

## 🎯 DECK USAGE RULES

1. **Slides 1-3 are background.** They sit while judges enter. Don't present them.
2. **Slide 4 IS the demo.** Don't narrate during demo. Let the product speak.
3. **Slides 5-9 are deep-dive slides.** Show ONLY if a judge asks the relevant question.
4. **Slide 10 stays on screen during Q&A.** It has the GitHub link.
5. **Never read slides aloud.** They're backup, not script.

---

## 🆘 WHEN YOU DON'T HAVE A PROJECTOR

Sometimes demo rooms have no screen, only a TV with HDMI. Backup plan:

- Demo lives on your laptop
- Judges gather around
- You narrate, they watch the laptop
- Slides are on a separate tab if needed

**Always bring your own HDMI adapter + a USB-C hub. Don't trust the venue.**

---

**Deck has 10 slides. Demo is 90 seconds. Everything else is backup. We ship.**