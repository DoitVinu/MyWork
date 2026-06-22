# Straw-man PRD — LinkedIn Matched Audiences via LeadChain in Zoho ABM

**Version:** v0.3 (straw-man) · **Status:** Draft for use-case review — built to be torn apart, not approved
**Surface:** ABM v2 (Zoho CRM) · **Owner:** Vinu (PM, ABM)
**Scope of this doc:** Account/Company-list activation only. First cut. No engagement loop.

---

## 0. One-line summary

ABM lets a user push a segment's **accounts** to a **LinkedIn Company Matched Audience** from inside CRM, via LeadChain, and keeps that audience continuously in sync with the segment. **No CSV export, no manual re-upload, no second tool.** That sync-automation is the entire v1 value. The loop does not close in v1.

---

## 1. Problem & first principles

ABM customers running account-based plays want to activate CRM-resident **accounts** as paid LinkedIn audiences without exporting CSVs or leaving CRM, and ideally see the resulting signal back on the account. Today: manual export → LinkedIn upload → no closed loop, and the audience goes stale the moment segment membership changes.

**First principles (unchanged, load-bearing):**
- **CRM is the single system of record.** ABM reads from CRM modules; it does not own data.
- Therefore: ABM hands segment membership to LeadChain → LeadChain syncs to LinkedIn and writes any return (leads, later engagement) back into CRM modules → ABM *reads* those modules. ABM stores at most a pointer/flag.
- **Competitive parity ≠ product fit.** This feature exists because Demandbase/6sense offer it. It was pressure-tested against ABM fit (Section 9) before scoping.

---

## 2. The honest boundary of v1 (read this before anything else)

**v1 is a one-way activation feature.** ABM pushes the segment in front of LinkedIn, keeps it synced, and confirms it matched. Nothing comes back that gets scored. The account record learns nothing from the ad in v1.

Why: the per-account engagement signal (LinkedIn's Company Engagement Report) is only available via the **Company Intelligence API**, which is a LinkedIn **private, approval-gated API, separate from the Matched Audiences API**. LeadChain has Matched Audiences access (it builds audiences today); it does **not** (assumed) have Company Intelligence access, and we are **not** waiting on that approval for v1.

**Consequence — naming (LOCKED):** in v1 this is a **LinkedIn Activation** capability, not an Engagement one. It lives under a **distinct "LinkedIn Activation" surface** and is **not associated with the Engagement model in v1** (no signal flows back to score). Engagement gains LinkedIn data only in v2.

---

## 3. Scope

### In scope (v1)
- Push a segment's **accounts** → **LinkedIn Company Matched Audience** via LeadChain.
- Continuous sync: audience tracks segment membership (static or dynamic).
- Activation surface in ABM: list of pushed audiences + status + matched count.
- Detail view via iframe of the LeadChain card.
- Direct actions (pause/resume/re-sync/delete) where LeadChain exposes an API; iframe fallback otherwise.
- Two conditional, narrow return signals (Section 6) — neither universal.

### Explicitly out of scope (v1)
- **Contacts / Contact-list (User) push.** Cut. Rationale in Section 9.
- **Per-account engagement signal back into ABM** (Company Intelligence API) → **v2**.
- **Persona/seniority targeting controlled from ABM** — structurally campaign-side in LinkedIn; ABM can only *suggest* facet values (Section 7).
- Predictive Audiences (LinkedIn's sanctioned small-segment expansion) → **v2 horizon**.

---

## 4. Activation flow

1. **Segment detail → "Push to LinkedIn Matched Audiences."**
2. Prompt confirms **Accounts** (Company list). (No Contacts option in v1.)
3. **No contact criteria** — the segment *is* the list. State this explicitly in UI.
4. **Pre-push size check** (Section 5) runs before anything is sent.
5. **Connection:** if not connected to LeadChain → authenticate via Zoho → open LeadChain↔LinkedIn connect page as **iframe inside ABM** → configure → return. LeadChain is named here (auth), invisible at runtime.
   - **Zero case:** customer never signed up for LeadChain → ABM drives them into the LeadChain integration.
   - **Partial-integration case:** customer may already have LeadChain connected for only the Accounts *or* only the Contacts module → ABM reconciles; **Accounts module is mandatory** (we push accounts).
6. **Source filtering — the tag-bridge** (Section 8): ABM resolves "which accounts" into a filter LeadChain understands.
7. **Field mapping** (set by ABM behind the scenes, mirrors LeadChain's Company mapping): `Company Name ← Account Name`, `Company Website Domain ← Website`, `Company Page URL ← <enriched field>` (Section 7, join key).
8. **Publish.** Audience created; sync begins.

---

## 5. The 300 floor — two gates, two behaviors

LinkedIn enforces **two independent 300-thresholds** on company lists. They behave differently and the UI must treat them differently.

| Gate | Rule | Enforced | v1 behavior |
|---|---|---|---|
| **Gate 1 — upload floor** | List must have **≥ 300 rows** to upload. For a company list, rows = **accounts**. | LinkedIn, at ingestion | **Hard wall.** A sub-300-account segment cannot be uploaded. Block at push with a clear message; **offer** (not force) combining segments or broadening. No "proceed anyway." |
| **Gate 2 — serving floor** | Audience must **match ≥ 300 members** before the campaign serves. Builds until then. | LinkedIn, at serve | **Soft.** Upload succeeds; **warn** ("may not serve until 300 members match; projected ~N") and **let the user proceed.** |

**Locked product rule:** never force segment-combination or segment-bloat to hit 300. Offer it; warn loudly; proceed wherever LinkedIn physically permits. The only place "proceed" is impossible is Gate 1 (LinkedIn rejects the upload).

**Pre-push projection (mandatory UI):** show estimated matched size = accounts × expected company match rate (~90–98%) and flag both gates.

**Open call for review — RESOLVED:** when a segment is under the Gate-1 wall, **create a "pending — cannot upload" audience and surface the failure as status** (not a hard block). Pair with the auto-inactivate hygiene rule (Section 10) so a perpetually-pending audience doesn't linger.

---

## 6. Return signal in v1 — honest three-tier picture

A large share of LinkedIn B2B ad activity **never touches the customer's website** (Lead Gen Forms, message/conversation ads, brand-awareness/video). So SalesIQ can never be the general engagement mechanism. The honest v1 picture, in priority order:

1. **Lead-back via LeadChain (most reliable).** For *lead-gen-objective* campaigns, leads flow back through LeadChain into **CRM**. A new lead enters **ABM only if it meets the ABM Account Entry Criteria** — not automatically.
2. **SalesIQ + UTM visit attribution (optional, conditional).** Only for *website-objective* campaigns where the customer **has SalesIQ** and the landing page is tracked. Ad → tracked landing page → SalesIQ identifies the visiting account → if that account is in a pushed segment, attribute the (already-scored, existing model) SalesIQ visit to the LinkedIn campaign. **Surfaced as recommended setup, not mandated** — mandating SalesIQ would needlessly block the larger Lead-Gen-Form use case.
3. **No signal.** Awareness/video/message campaigns, or customers without SalesIQ → "audience pushed, N matched" only.

**The push itself is never scored** (fire-and-forget, no buyer intent). Settled.

**UI nudge at configuration:** "Running a website-visit campaign? Connect SalesIQ to close the loop." Conditional guidance, not a gate.

---

## 7. Match / attribution join key

- **Join key = company website domain** (the proven LinkedIn↔CRM company-match mechanism), with **LinkedIn Company Page URL** as the match-rate booster (Page URL should end in the company name, not a numeric ID).
- **Page URL is populated via existing ABM Data Enrichment.** v1 should **prompt/strongly recommend** Page URL enrichment before push — it is both the match-quality lever and (in v2) the attribution join-back key.
- **Coverage caveat:** enrichment is never 100%; long-tail/SMB/net-new accounts are likeliest to lack a Page URL. UI should reflect projected match quality per segment based on which identifiers each account has. Website domain is the fallback.

---

## 8. Source filtering — tag-bridge (the key integration decision)

LeadChain currently filters its CRM source by **CRM tags** and **CRM campaigns** — it has **no concept of an ABM segment**. Bridging options:

- **v1-safe (ships today, no LeadChain change): managed tag.** ABM writes a system-managed tag (e.g. `ABM_Seg_<id>`) onto every account in the segment and keeps it in sync as membership changes; the LeadChain chain filters on that tag. Honors "always in sync with the segment."
- **Preferred (ask to LeadChain team): native "ABM Segment" source.** LeadChain adds *ABM Segment* as a third Segmentation source type alongside tags/campaigns. Cleaner; avoids CRM tag pollution.

**Why the preferred version is worth asking for (don't assume they're busy):**
- **Tag pollution** — system tags sprayed across Account records confuse CRM admins.
- **Collision risk** — tags are user-editable; a user could delete one and silently break the sync.
- **Dynamic-segment churn** — frequent re-evaluation = constant tag write/delete traffic on Accounts (modification timestamps, workflow triggers, audit noise).

**Framing for the ask:** "Can Segmentation accept an ABM Segment ID as a source type? You already support tag and campaign filters; this is one more source that resolves to a record set, and it saves writing throwaway tags onto customer CRM data." Likely small. **Do not block the PRD on their answer** — ship on the tag-bridge, file the native source as the preferred upgrade. "Show both" is acceptable, but default principle: **don't make the customer reason about CRM tags to use an ABM feature.**

---

## 9. Why these scoping decisions (the pressure-test record)

- **Matched Audiences targets your list directly, not lookalikes.** Lookalike/expansion is a separate opt-in product. So a company audience = your accounts, matched 1:1.
- **Contacts branch cut** because it is strictly worse for ABM: (a) PII export (GDPR), (b) most likely to fall below the 300 floor, (c) **no per-person matched/unmatched report exists** (only companies get one), and (d) CRM-`Title`-filtered contact pushes still miss net-new buyers you don't already have. The persona goal is better served by the company branch + campaign-side targeting.
- **The small-segment vs. large-list contradiction is real for raw counts, mostly false for the ABM job.** The 1,000/10,000 numbers are LinkedIn's *broad-reach efficiency* recommendations — the opposite job from ABM. ABM pays a premium to hit named accounts; a tight, costlier audience is the *correct* use, not a failure. The only hard constraint is the 300 floor (Section 5), resolved via **option C: push a deliberately broad account set (≥300) and achieve precision through LinkedIn's campaign-side targeting facets** — *not* by bloating tiny segments. Broad-push is **not mandatory**; small segments simply hit the Gate-1 wall and are handled per Section 5.

---

## 10. Lifecycle (sync, deletion, ownership)

### Sync model — periodic, not instant (benchmarked against Demandbase)
Demandbase — the category leader — runs **scheduled nightly batch sync**, not real-time: first sync takes 24–48h to build the audience, subsequent syncs run nightly. Their "continuous sync" marketing language is, mechanically, a daily job. **LinkedIn's own audience refresh is not instant either.** So:

- **ABM commits to periodic (nightly/scheduled) sync, not real-time.** "Always in sync with the segment" means *re-evaluated each sync cycle and the delta pushed* — not second-by-second. State the real SLA in-product: **lag measured in hours.**
- **Dynamic segments are the mechanism:** each sync cycle re-runs the segment criteria and pushes added/removed accounts. (Same pattern Demandbase uses with dynamic lists.)
- **Borrow these proven patterns:**
  - A **scheduler** (optional start/stop) rather than only "on/off."
  - **Auto-inactivate after N idle days** (Demandbase uses 30 days of zero records processed) — hygiene against dead audiences.
  - **Edit-while-live = deactivate → edit → reactivate** (Demandbase requires this) — defines how we handle a segment edited mid-sync.
  - **Status vocabulary:** Active / Pending (first sync) / Scheduled / Inactive.
  - **Per-sync metrics to surface:** Last Sync (accounts added/removed), match rate, audience-size-over-time.

### Deletion cascade — decoupled (confirmed: matches Demandbase)
**Deleting an ABM segment stops syncing; it does NOT delete the LinkedIn audience.** Rationale, and Demandbase precedent:
- The audience may already be live in a running campaign **spending budget** — destroying it from under the campaign is worse than leaving it.
- Demandbase explicitly warns the two systems don't auto-cascade ("if a campaign is deleted in LinkedIn, Demandbase keeps attempting to sync; to stop it, edit or delete the audience"). Teardown is an **explicit action on the audience**, decoupled from the source list.
- **v1 behavior:** segment delete → sync halts, audience frozen at last-synced state, marked Inactive. Audience removal is a separate, explicit user action.

### Chain ownership — ABM owns it end-to-end (locked)
ABM auto-creates the LeadChain chain per segment behind the scenes and **owns its full lifecycle** (create, sync, deactivate). The user never manages the chain directly; LeadChain stays runtime-invisible.

---

## 11. v2 horizon (architecture should leave hooks, promise nothing)

- **Company Intelligence API** (private, gated) → per-account paid+organic engagement back into CRM → **this is when the feature graduates into the Engagement model**, regardless of campaign type. The single biggest unlock.
- **Predictive Audiences API** (private, rides on Matched Audiences access) → LinkedIn's sanctioned way to seed a *tight* ABM segment and expand to a servable audience while preserving intent — the proper fix for the 300 floor, philosophically aligned with ABM. Don't foreclose it.

---

## 12. Decisions from review (resolved)

1. **Gate-1 under-300 behavior:** **Pending audience with error.** Create the audience in a "pending — cannot upload (below 300 accounts)" state and surface the failure as status (rather than hard-blocking at push). *Note for design: pair with the auto-inactivate hygiene rule so a perpetually-pending audience doesn't linger forever.*
2. **Tag-bridge:** **Ship both** — v1-safe managed tag **and** pursue the native ABM-Segment source with the LeadChain team. Surface both options to the user.
3. **Surface placement:** **Distinct "LinkedIn Activation" surface — NOT under Engagement.** v1 does not associate this with the Engagement model at all (no signal flows back to score). It graduates toward Engagement only in v2 when per-account signal exists. (Name: "LinkedIn Activation.")
4. **LeadChain capability:** **Confirmed — LeadChain tracks the audience only.** Company Intelligence API is **not** held by LeadChain (assumed not yet) → per-account engagement is **firmly v2**.
5. **Deletion cascade:** **Deleting a segment stops syncing only; the LinkedIn audience is NOT deleted.** (See Section 10.)

### Still to verify with the LeadChain team (not blocking v1)
- Whether LeadChain can add **ABM Segment** as a native Segmentation source (Section 8, item 2 above).
- **Company Intelligence API** entitlement / timeline (for v2 engagement).

---

*End of straw-man v0.3. Next step: walk use-cases one at a time against the LeadChain screenshots, then build the activation-surface mockup from the existing ABM HTML.*
