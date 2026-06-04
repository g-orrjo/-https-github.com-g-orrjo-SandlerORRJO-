# Tender Qualification Platform — Strategy, Build Recommendations, Target Markets & Pricing

**Prepared for:** the build team (Claude Code) + commercial stakeholders
**Context:** First-pass build trialled for security client **Prime Group** (`prime-group-tenders.vercel.app`). Goal: turn it into a **sellable product** usable by any company that bids for public-sector tender work.
**Date:** June 2026

> **How to read this doc:** Sections 1–4 are grounded in researched fact (UK tender market + a feature review of the current build from screenshots). Sections 5–7 (roadmap, target markets, pricing) are **recommendations/hypotheses to validate**, anchored to the market data — not settled facts. Confidence is flagged throughout. Pricing numbers are starting points for testing, not guarantees.

---

## 1. Executive summary

The current build is **not** another horizontal tender-alert feed (the crowded, commoditised end of the market). It is a **vertical, multi-company bid-qualification cockpit**: it discovers a relevant tender, scores its *fit* per operating company, issues a **bid / no-bid / review / watch** verdict with reasoning, flags **accreditation gaps**, tells the user the next action, and deep-links to the official notice.

That end-to-end chain — **discover → score → route to the right entity → qualify with reasoning → flag gaps → recommend action → link to source** — is something **none of the five established UK platforms complete**. They stop at "discover → score."

- **The defensible moat:** sector-deep, *multi-entity* qualification reasoning. Hard for incumbents to copy because it requires modelling each company's real capabilities and accreditations.
- **The biggest open risk:** **data pipe breadth & freshness** is unproven. This is precisely the incumbents' core strength. Close it and nothing they ship competes with the output.
- **The commercial wedge:** the best-rated incumbents win on transparency + intelligence; the worst-rated are sunk almost entirely by **auto-renewal/billing complaints**. A transparent, fair-cancellation, intelligence-led product attacks both.

---

## 2. What has been built (verified from the live build)

Confirmed features observed in the Prime Group trial:

| Capability | Evidence |
|---|---|
| Vertical, multi-company board | "Security Tender Board — live UK security & CCTV opportunities"; tabs per group company: Master / Trust Hire / Prime Secure / Evergreen / Select Group / Archangel / V360 |
| Dashboard KPIs | Opportunities (5) · Closing ≤7D (3) · Qualified (1) · Buyers (5) |
| Numeric relevance scoring | **FIT** score per opportunity (e.g. 64 / 68 / 56) and per company (Select Group 74, Prime Secure 72) |
| Verdict engine | **bid / no-bid / review / watch** statuses |
| Per-company qualification ("PER-COMPANY READ") | Reasoned bid/no-bid for each group company, e.g. "Archangel — no-bid: behaviour-detection software overlay… out of scope for a supply-and-install contract" |
| Domain-specific gap flags | "⚠ confirm NSI/SSAIB + Constructionline if required at PQQ"; SIA ACS, Secured by Design, CHAS referenced |
| Structured notice detail | Buyer, Value (£100k), Deadline, Region, Sector, Source (contracts-finder) |
| Action guidance | "Action: closes in 4 days — request the lot documents now…" |
| Deep link to source | "view official notice ↗" |
| Search & filters | Free-text + Any deadline / Any status |

**Unknowns to confirm with the team (not visible in screenshots — do NOT assume):**
1. **Sourcing & freshness** — footer read "5 shown · generated 2026-06-04." Is the feed *live and continuously refreshed*, or a generated snapshot? Only `contracts-finder` was seen as a source.
2. **Coverage breadth** — is Find a Tender + devolved portals (Public Contracts Scotland, Sell2Wales, eTendersNI) wired in?
3. **Company profile input** — are company capability profiles editable/self-serve, or hard-coded?
4. **Multi-tenancy/auth** — is there account/login/role separation for selling to multiple customers?
5. **Pre-tender pipeline** — everything shown is live/closing tenders; no early-signal/expiring-contract layer seen.
6. **Alerts** — is there email/push notification, or dashboard-only?

---

## 3. Competitive benchmark — the UK incumbents (researched)

> Ratings are search-index snapshots (June 2026) and drift — re-verify before external use. Most pricing in this market is **not publicly published**.

| Platform | Owner | Type | Rating (indexed) | Pricing | Contract |
|---|---|---|---|---|---|
| **Tracker Intelligence** | BiP Solutions | Traditional alerts + intelligence | 2.9 (Tracker page) / 4.1 (BiP, ~219 rev) | Quote-only; unofficial ~£1k–£5k+/yr | Annual, auto-renew, 30-day notice |
| **Tenders Direct** | **Proactis** (acquired Millstream 2016 — *not Mercell*) | Traditional alerts, human-curated | 4.4–4.7 (~209–223 rev) | Quote-only (Basic/Core/Premium) | Annual, auto-renew, 30-day-from-invoice |
| **Supply2Gov** | BiP Solutions | Entry-level alerts | 2.6 (~78 rev, ~55% 1-star) | Free single region; unofficial ~£300–500/yr | Auto-renew, 14-day / 1-month notice |
| **Stotles** | Independent (Series A $13M/£9.6M, May 2025) | Modern intelligence SaaS | 4.8 (Capterra, 12 rev) | **Published**: Free; ~£50/user/mo; Growth from ~£873/mo; Expert custom | Likely annual (not stated) |
| **Tussell** | Independent (founded 2015) | Spend/market intelligence | No public product rating | Quote-only, no free tier | Annual |

**Free government baseline (matters for value framing):** Find a Tender (Central Digital Platform, enhanced under the Procurement Act 2023, live 24 Feb 2025) + Contracts Finder + devolved portals — all free, with profile reuse via share codes.

**Three corrections vs common assumptions:**
1. Tenders Direct is **Proactis**, not Mercell.
2. **AM Bid** is now owned by **Thornton & Lowe** (Dec 2025).
3. Stotles' multiple funding figures are **one** $13M/£9.6M round.

**Market size:** UK gross public-sector procurement ≈ **£434bn in 2024/25** (HM Treasury PESA 2025) — ~£1 in every £3 of public spending; direct SME spend ≈ £45.4bn (2024).

---

## 4. Where this build wins / where it's behind (scorecard)

| Dimension | Verdict vs incumbents |
|---|---|
| **AI / bid execution** | **Clearly ahead.** Only Stotles ships generic AI bid/no-bid. Per-company, sector-aware reasoning + accreditation-gap flags + next action is best-in-class. **This is the moat.** |
| **Matching / "ideal contract"** | **Ahead on depth** (matches to specific company capability, FIT per entity), **unproven on self-serve** (can a customer tune their own profile?). |
| **Intelligence & pipeline** | **Partial.** Strong per-notice reasoning, but **no pre-tender pipeline** (Stotles/Tussell's premium "Early Opportunities" layer). Gap to close. |
| **Data coverage / freshness** | **Behind / unproven.** Incumbents pull 500–1,000+ sources continuously. Only contracts-finder seen. **Biggest risk and #1 priority.** |
| **Commercial model** | **N/A yet** (internal tool). Clean wedge available: transparent pricing + fair cancellation beats incumbents' worst-rated trait. |

**One-line strategic position:** *Behind only on the data pipe (an engineering/sourcing problem you can close); ahead on the qualification-and-action layer (a product problem they can't easily close).*

---

## 5. Build roadmap recommendations (for the Claude Code team)

Ordered by leverage.

### P0 — Prove and broaden the data pipe (neutralises the incumbents' one advantage)
- Ingest **Find a Tender** + **Contracts Finder** + devolved portals (Public Contracts Scotland, Sell2Wales, eTendersNI) on a **continuous refresh** (not a generated snapshot).
- Normalise notices to a common schema (buyer, value, CPV, region, sector, deadline, lots, source, official URL).
- Be Procurement Act 2023 / Central Digital Platform-aware (new structured notice types since 24 Feb 2025; handle PIN / tender / award / pipeline notice types correctly — note that incumbents have struggled with mis-categorisation here, which is an opening).
- Show data freshness/provenance explicitly ("last refreshed", source per notice) — trust signal.

### P1 — Make it multi-tenant & self-serve (turns a tool into a product)
- Accounts, login, roles (admin / bid-manager / viewer), and **org isolation** so multiple customers can be hosted safely.
- **Editable company capability profiles**: services, accreditations (NSI/SSAIB, SIA ACS, CHAS, Constructionline, ISO certs), regions served, value bands, frameworks held. The FIT engine reads from these.
- Onboarding flow that captures the above in <15 min.

### P2 — Productise the moat
- Make the **per-company qualification + accreditation-gap engine** configurable per sector (security today; FM, construction, IT, healthcare next). Each vertical needs its own accreditation/keyword model.
- Capture verdict outcomes (did they bid? did they win?) to create a feedback loop and a **win-rate metric** — a powerful sales proof point and a moat deepener.

### P3 — Add the premium intelligence layer (unlocks higher pricing)
- **Pre-tender pipeline**: expiring contracts 12–24 months out, framework expiry, early signals from buyer documents — this is what lets Stotles/Tussell charge premium.
- **Buyer intelligence**: incumbent, spend history, framework membership, contacts.
- **Alerts**: email/Slack digest + closing-soon nudges. (Dashboard-only loses to incumbents on habit-formation.)

### P4 — Bid execution
- AI-assisted draft responses using the qualification read + a reusable content/answer library (mirrors Stotles' direction, but vertical-tuned).

### Cross-cutting
- **Commercial hygiene as a feature:** no auto-renewal traps, clear cancellation, transparent in-app pricing. This is a marketed differentiator, not just policy — it directly attacks the incumbents' worst reviews.

---

## 6. Target markets (to make it sellable)

The product's unique strength is **multi-entity, capability-aware qualification in a regulated/accredited vertical**. Prioritise markets that share Prime Group's shape: **high tender frequency + meaningful capability/accreditation nuance + (ideally) multiple bidding entities.**

### Tier 1 — Best fit (lead with these)
1. **Multi-company groups / holding groups that bid across several operating entities** (like Prime Group). The multi-entity routing is unique to you — *nobody else does this*. Security groups, FM groups, construction groups, care-home groups, MSP groups.
2. **Bid consultancies & bid-writing agencies** (Thornton & Lowe, Executive Compass tier and the long tail of smaller firms). They manage *many clients* = inherently multi-entity. **White-label** is the natural model — they resell qualification under their brand. High-value, sticky, multiplies reach.
3. **Accreditation-heavy specialist SMEs in high-frequency public verticals:**
   - **Security & CCTV / guarding** (proven) — NSI/SSAIB, SIA ACS, Secured by Design
   - **Facilities management & cleaning** — CHAS, SafeContractor, ISO
   - **Construction / M&E / fire & electrical** — Constructionline, CHAS, NICEIC, Gold/Silver memberships
   - **Healthcare & social care providers** — CQC, NHS frameworks
   - **IT / MSP / cyber** — Cyber Essentials Plus, ISO 27001, G-Cloud

### Tier 2 — Strong secondary
4. **Franchise networks & buying groups** — central board routing opportunities to local franchisees by region/capability (a natural multi-entity use case).
5. **Trade bodies / sector associations** — offer a member-benefit tender board for their sector.
6. **Professional services & consultancies** bidding into public frameworks (architecture, engineering, training, recruitment).

### Tier 3 — Expansion / longer-term
7. **Wider public/private B2B procurement** beyond the public sector (large private buyers' portals).
8. **Adjacent geographies** (Ireland is already in the data; later EU/TED).

### Go-to-market sequencing
- **Now:** land Prime Group as the reference customer + case study (capture win-rate data).
- **Next:** 3–5 design-partner SMEs in **one** new accredited vertical (FM or construction) to prove the model generalises beyond security.
- **Then:** sign 1–2 **bid consultancies** for white-label — fastest route to volume.
- **Positioning line:** *"Don't just find tenders — know which ones to bid, with which company, and why."*

---

## 7. Recommended price points (hypotheses to validate)

> Anchored to researched incumbent pricing: Supply2Gov free–~£500/yr; Tracker ~£1k–£5k+/yr; Stotles Free / ~£50 user/mo / Growth ~£873/mo; bid consultancies charge **per bid** (commonly £1k–£5k+). The qualification layer justifies pricing **above** commodity alerts and **below** managed bid-writing. **All figures are starting points to A/B test, not fixed.**

### SaaS subscription (annual, billed monthly or annually; transparent; easy-cancel)

| Tier | Who | Recommended price | What's included |
|---|---|---|---|
| **Free / Starter** | Lead-gen, solo bidders | **£0** | Single company profile, one sector, limited live opportunities, basic FIT score. (Mirrors Stotles' free tier — drives signups, undercuts Supply2Gov.) |
| **Pro (single company)** | Specialist SME, one bidding entity | **£150–£300 / month** (~£1,800–£3,600/yr) | Full coverage in one vertical, FIT + bid/no-bid verdicts, accreditation-gap flags, alerts, action guidance, deep links. Priced between Supply2Gov and Tracker, justified by the qualification layer. |
| **Group / Multi-company** | Holding groups, multi-entity bidders (Prime Group profile) | **£500–£1,200 / month** (~£6k–£14k/yr), tiered by number of entities | Everything in Pro + **per-company routing**, multi-entity FIT comparison, consolidated board, role-based access. **This is the unique tier — price for the value, not per-seat.** |
| **Intelligence+ (add-on or top tier)** | Groups wanting pipeline | **+£300–£600 / month** | Pre-tender pipeline, buyer/incumbent intelligence, framework-expiry tracking. (Matches the premium layer Stotles/Tussell charge for.) |
| **Agency / White-label** | Bid consultancies | **£1,000–£3,000 / month** base + **per-client** pricing (e.g. £50–£150/client/mo) | Multi-client management, white-label branding, API. Volume play. |

### Usage / managed add-ons (optional revenue on top)
- **Per-bid AI draft pack:** £100–£300 per qualified opportunity (sits below the £1k–£5k bid-writing market — an upsell, not a competitor to consultancies).
- **Done-with-you qualification review:** premium services retainer for groups without an internal bid team.

### Pricing principles (lead with these in marketing)
1. **Publish your prices.** Only Stotles does in this market — instant trust advantage.
2. **No auto-renewal traps; cancel anytime / 30-day rolling option.** Directly attacks the #1 complaint that sinks Tracker (2.9) and Supply2Gov (2.6).
3. **Free tier as the funnel** — beats Supply2Gov's crippled free tier and pulls signups off the gov portals.
4. **Annual discount** (e.g. 2 months free) to improve retention without locking people in punitively.
5. **Price the Group tier on value, not seats** — the multi-entity routing has no direct competitor, so it carries premium pricing.

### Validation plan before locking prices
- Test 3 price points per tier with design partners.
- Track willingness-to-pay vs incumbent quotes customers are already receiving.
- Use Prime Group win-rate data to build an ROI story ("one won £100k contract pays for years of subscription") — the strongest justification for the Group tier.

---

## 8. Key risks & caveats
- **Data coverage/freshness is the make-or-break.** Without a live, broad pipe, the qualification layer has nothing to chew on and incumbents win on breadth. **Fund P0 first.**
- **Vertical depth doesn't auto-generalise.** Each new sector needs its own accreditation/keyword model. Budget for that per vertical.
- **AI qualification must stay accurate.** A confident wrong "no-bid" loses trust fast. Keep a human-review path and capture outcome feedback.
- **Ratings/pricing in §3 are indexed snapshots** — re-verify before any external/sales use. Most incumbent pricing is unpublished; "typical cost" figures for Tracker/Supply2Gov are unofficial third-party estimates.
- **No regulator/Which?/court action** was found against any named tender-alert provider — do not repeat competitor-blog "mis-selling" claims as established fact.

---

## 9. Sources (selected)
- Find a Tender / Central Digital Platform factsheet — gov.uk
- Procurement Act 2023 go-live (24 Feb 2025) — Bevan Brittan; UHY Hacker Young
- UK procurement spend £434bn (2024/25) — House of Commons Library CBP-9317 (HM Treasury PESA 2025)
- Stotles pricing & Series A — stotles.com/pricing; actoncapital.com; uktechnews.info
- Tenders Direct ownership (Proactis) — tendersdirect.co.uk/company/proactis-tenders; Companies House SC115090
- Trustpilot pages — Tracker Intelligence, BiP Solutions, Supply2Gov, Tenders Direct
- Capterra/Software Advice — Stotles
- Tussell — tussell.com/plans, /about
- AM Bid → Thornton & Lowe — thorntonandlowe.com (Dec 2025)

*Full source list available in the underlying research notes.*
