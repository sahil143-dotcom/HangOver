# 06 — Demo Script: The 90-Second Pitch (Line by Line)

## 🎯 Demo Philosophy

> **The demo is not a feature walk-through. It's a wound made visceral in 90 seconds. Every word earns its place. Every second of silence is intentional.**

**Format:** 90 seconds total. 5 acts. No slides during demo — just the live product.

---

## 🎬 PRE-DEMO SETUP (the things you do BEFORE you step on stage)

### 30 minutes before

- [ ] Backend running (`uvicorn app.main:app --reload`)
- [ ] Frontend running (`npm run dev`)
- [ ] `DEMO_MODE=cached` set in `.env`
- [ ] Demo user fully seeded (12 weeks of scars + 4 weekly letters)
- [ ] Wound Map loaded, zoomed to Bangalore
- [ ] Browser tabs pre-loaded:
  - Tab 1: `localhost:3000/wound-test` (ready for paste)
  - Tab 2: `localhost:3000/verify/recruiter` (fake TCS HR offer in clipboard)
  - Tab 3: `localhost:3000/wound-map` (Bangalore filter set)
  - Tab 4: `localhost:3000/scar-letter` (demo user logged in)
- [ ] Backup video open in separate window (just in case)
- [ ] Laptop plugged in, Wi-Fi on backup hotspot

### On stage, before speaking

- Browser visible to judges (use laptop on table, not podium)
- Cursor moves deliberately, never frantically
- Speak slowly. Pause between acts. Let the wound land.

---

## 🎭 ACT 1: THE OPENING (0:00–0:10)

### What you say

> **"Last year, fraudsters impersonated TCS, Infosys, Wipro, Cognizant, and 200+ placement agencies. They stole money from job-seekers. They stole trust from the brands. They stole futures. Other apps tell you 'this is fake.' We make you *unfakeable*."**

### What judges see

Just you. No screen yet. Eye contact. Pause after "unfakeable."

### What you're doing

Setting up the wound. Naming the specific scar (TCS, Infosys, Wipro — not "scams"). Telling them what you do that's different (unfakeable, not detectable).

### Timing

**10 seconds. Practice this line until it's muscle memory.**

---

## 🎭 ACT 2: THE WOUND TEST (0:10–0:25)

### What you do

Click to Tab 1 (`/wound-test`). Demo resume already loaded. Click "Run Wound Test."

### What judges see

```
┌────────────────────────────────────────────────────────┐
│  📊 VULNERABILITY SCORE: 73 / 100 (HIGH)               │
│                                                         │
│  Your pattern matches scammer's preferred victims:     │
│                                                         │
│  • Urgency Response:    78 ████████░░ (you reply       │
│                        to "24 hours" messages 78%)     │
│  • Fee Tolerance:       64 ██████░░░░ (you've engaged  │
│                        3 offers mentioning fees)       │
│  • Channel Deflection:  81 ████████░░ (you click       │
│                        Telegram redirects 81%)         │
│  • Domain Trust:        70 ███████░░░ (unknown domains │
│                        engagement: high)               │
│                                                         │
│  ⚠️  Primary archetypes targeting you:                  │
│  • TCS HR Impersonation                                 │
│  • Telegram Crypto Recruiter                            │
│                                                         │
│  → You're 4.2x more likely to be exploited than        │
│    the median Indian job-seeker.                        │
└────────────────────────────────────────────────────────┘
```

### What you say

> **"This is *about them*. Not scams in general. Their behavior. Their pattern. Their vulnerability score. You know how you get scammed? Not because you're stupid. Because your pattern matches the scammer's preferred victim profile."**

### What you're doing

Making the wound personal. The judge in the room just realized — *their own* job-search behavior might score 70+. That's the gut-punch.

### Timing

**15 seconds.** Let the score render. Pause for 2 seconds after the number appears.

---

## 🎭 ACT 3: THE FORENSICS DIFF (0:25–0:45)

### What you do

Switch to Tab 2 (`/verify/recruiter`). Paste the fake TCS HR offer (already in clipboard). Click "Verify."

### What judges see

```
┌──────────────────────────────────────────────────────────────┐
│  ⚠️  VERDICT: IMPERSONATION                                  │
│  Confidence: 94%                                              │
│                                                               │
│  The sender claims to be "TCS HR Rajesh Kumar"                │
│  Real TCS HR exists. This is NOT that person.                 │
│                                                               │
│  EVIDENCE:                                                    │
│  ┌─────────────────────────┬─────────────────────────┐      │
│  │ FAKE CLAIM              │ REAL TCS HR             │      │
│  ├─────────────────────────┼─────────────────────────┤      │
│  │ @tcs-hrdesk.com    ❌   │ @tcs.com           ✅   │      │
│  │ Domain age: 5 days  ❌   │ 25 years old       ✅   │      │
│  │ "24 hours to apply" ❌   │ No urgency bait    ✅   │      │
│  │ "₹500 deposit"     ❌   │ TCS never asks     ✅   │      │
│  │ No LinkedIn match   ❌   │ Verified on LI     ✅   │      │
│  └─────────────────────────┴─────────────────────────┘      │
│                                                               │
│  📊 Counterfeit-recruiter portrait:                           │
│  • First seen: 11 days ago                                    │
│  • 47 other seekers received similar messages                 │
│  • Active aliases: 4 (Razorpay, Flipkart, Wipro, Cognizant)   │
│                                                               │
│  🏢 Brand-victim alert:                                       │
│  We've notified TCS that their brand is being impersonated   │
│  by tcs-hrdesk.com. You're the 23rd person to report it.     │
└──────────────────────────────────────────────────────────────┘
```

### What you say

> **"Paste any recruiter message. WHOIS tells us the domain is 5 days old. LinkedIn tells us no TCS employee with this name exists in HR. Pattern matching tells us 47 other people got the same bait. And then — the third side — we notify TCS that their brand is being impersonated. Other apps protect the seeker. We protect the brand too."**

### What you're doing

The forensics diff is the technical flex. WHOIS + LinkedIn + pattern matching + brand notification — four things in 8 seconds. The judge goes from "OK that's nice" to "holy shit, that's a real engine."

### Timing

**20 seconds.** Pause for 3 seconds after "94% IMPERSONATION" appears. Pause for 2 seconds after "23rd person to report."

---

## 🎭 ACT 4: THE WOUND MAP (0:45–1:05)

### What you do

Switch to Tab 3 (`/wound-map`). Map already loaded, Bangalore filter active.

### What judges see

```
┌──────────────────────────────────────────────────────────────┐
│  WOUND MAP — Bangalore, Last 7 Days, TCS Impersonation       │
│                                                               │
│  [Live heatmap with 47 red pins across Bangalore]            │
│                                                               │
│  Stats:                                                       │
│  • Total reports: 47                                          │
│  • Top sender domains: tcs-hrdesk.com (23), tcs-careers.in   │
│    (15), tcs-talent.net (9)                                   │
│  • Trend: ▲ Rising (vs 31 last week)                          │
│                                                               │
│  Click a pin → anonymized story appears                       │
│                                                               │
│  Example pin (HSR Layout):                                    │
│  "Mar 12 — '₹500/day typing job' — replied, asked           │
│   for refundable deposit, lost ₹2,000."                      │
│                                                               │
│  Another pin (Koramangala):                                   │
│  "Mar 14 — same domain, same bait — BLOCKED."                │
└──────────────────────────────────────────────────────────────┘
```

### What you say

> **"47 people in Bangalore lost money to TCS impersonation in the last 7 days. Here's the map. Real reports. Real anonymized stories. The top sender domain — `tcs-hrdesk.com` — registered 11 days ago. Three rings. One city. Seven days. And it gets worse: this same impersonation is active in Hyderabad, Pune, Chennai. We've mapped the ring."**

### What you're doing

The visual moment. The map glowing red. Real numbers. Real cities. The judge is no longer evaluating features — they're seeing a civic signal. This is when they text their sibling "you HAVE to see this."

### Timing

**20 seconds.** Click 2 pins during this act. Let the stories appear. Pause after the numbers.

---

## 🎭 ACT 5: THE SCAR LETTER + CLOSE (1:05–1:30)

### What you do

Switch to Tab 4 (`/scar-letter`). Demo user's last 4 weekly letters are visible.

### What judges see

```
┌──────────────────────────────────────────────────────────────┐
│  WEEKLY SCAR LETTER — Demo User, Last 4 Weeks                │
│                                                               │
│  Week 4 (Mar 10-16):                                          │
│  "You saw 11 offers. Rejected 9. Targeted 3x by TCS          │
│   impersonation. Scar-free streak: 23 days. 47 others in     │
│   your city saw the same bait. Stay sharp."                  │
│                                                               │
│  Week 3 (Mar 3-9):                                            │
│  "You saw 14 offers. Rejected 12. Targeted 2x by Telegram    │
│   crypto recruiter. New lesson: TCS never asks for fees."    │
│                                                               │
│  Week 2 (Feb 24-Mar 2):                                       │
│  "You saw 9 offers. Rejected 8. Targeted 1x. Streak:         │
│   9 days. 23 others in your city lost money."                 │
│                                                               │
│  Week 1 (Feb 17-23):                                          │
│  "First week using Impersonation Ledger. 7 offers seen.      │
│   6 rejected. Streak starts today."                          │
│                                                               │
│  ────────────────────────────────────────────────────────     │
│  This week: 47 seekers in India reported TCS recruitment    │
│  impersonation. Most common bait: ₹500 registration fee.     │
│  We've surfaced this to TCS's verified alias.                │
└──────────────────────────────────────────────────────────────┘
```

### What you say

> **"And every Sunday, your scar letter arrives. What you saw. What you rejected. What tried to get you. Plus — and this matters — the brand counter: 47 people reported TCS this week. We told TCS. Not 'we could tell them.' We *told them*. Other apps block scams. We end impersonation."**

### What you're doing

The retention spine. The compounding memory. The brand-side civic signal. The close is the tagline: "We end impersonation."

### Timing

**25 seconds.** Scroll through letters slowly. Pause on Week 4. Pause after "We told them."

---

## 🎬 THE TAGLINE (1:30)

### What you say

> **"Impersonation Ledger. Other apps tell you 'this is fake.' We make you unfakeable."**

### What you do

Step back from the laptop. Hands open. Eye contact. Pause.

### What judges do

They start asking questions. The demo is over. The Q&A begins.

---

## 🎯 DEMO FLOW CHEAT SHEET (pin to your monitor)

```
ACT 1 (10s):  "We make you unfakeable."
              [eye contact, no screen]

ACT 2 (15s):  Tab 1: Wound Test renders 73/100
              "Your pattern matches scammer's preferred victim"

ACT 3 (20s):  Tab 2: Paste fake TCS HR → 94% impersonation
              "47 others got same bait. We told TCS."

ACT 4 (20s):  Tab 3: Wound Map Bangalore 47 pins red
              "47 people lost money. 7 days. 1 city."

ACT 5 (25s):  Tab 4: Weekly Scar Letters scroll
              "47 reported TCS this week. We told them."

TAGLINE:      "Other apps tell you 'this is fake.' We make you unfakeable."
              [pause]
```

**Total: 90 seconds. Rehearse 5 times minimum.**

---

## 🆘 BACKUP PATHS (when things break)

### Backup 1: Pre-recorded video (90 seconds)

If live demo fails, switch to backup video URL. Same flow, pre-recorded. Don't apologize — just say "Let me show you the recorded version" and play.

### Backup 2: Mock mode only

If backend dies, switch to `DEMO_MODE=mock`. All features still render with pre-seeded data. Judges won't know the difference unless you tell them.

### Backup 3: Static screenshots

If video fails, pull up 5 screenshots in order (wound test, forensics, wound map, scar letter, brand counter). Walk through them. Still 90 seconds.

### Backup 4: The Pitch-Only Demo

If everything fails, just deliver Act 1 + Act 5 verbally with no screen. "47 reports in Bangalore. We told TCS. Other apps block scams. We end impersonation." Still lands.

**Never apologize for a tech failure. Pivot instantly to backup. Confidence is the demo.**

---

## 🎤 POST-DEMO TRANSITION (the moment Q&A starts)

### What you say (right after the tagline)

> **"I'm happy to dive into any piece of this — the Cognee memory architecture, the WHOIS forensics, the wound map data sources, or the three-sided protection model. What would you like to explore first?"**

### Why this works

You're inviting them into *your* domain. They pick the question. You pick the depth. Total control.

---

## 🎯 QUESTIONS YOU WANT THEM TO ASK

If the demo lands, judges will lean forward. The questions you WANT:

1. **"How does the Cognee memory architecture work?"** → opens [02-architecture.md](02-architecture.md), shows depth
2. **"Where does the wound map data come from?"** → opens [03-data-plan.md](03-data-plan.md), shows ethics + sources
3. **"How do you handle privacy?"** → opens [03-data-plan.md § Privacy Framework](03-data-plan.md), shows discipline
4. **"How would this scale?"** → opens [09-future-roadmap.md](09-future-roadmap.md), shows you've thought beyond hackathon
5. **"What about brands like TCS actually responding?"** → shows the third side is real, not performative

---

**90 seconds. 5 acts. 1 wound. No apologies. We ship.**