# Acme Network OS: Complete Feature Spec

## Changes in this working session (production + delivery review)

**Production module (formerly "Spots", `acme-production.html`)**
- Renamed "Spots" → **Production** and promoted it to its own left-nav module in the shell (`acme-os.html`), alongside Inventory / Vetting / Outbound / Delivery, with a Show-in-nav toggle. Still also embedded inside the Vetting agent's Spots tab.
- Status filter consolidated from ~12 entries to clean pipeline tabs: **All open · Scheduled · With shows** (Requested + In production + Revision) **· In review** (Ready for QA + Buyer approval) **· Running** (Approved + Live) **· Complete**. The granular status still shows as the Status-column pill. A manual **Cancelled** status + per-row status select is being added so ops can move a spot back to In review, Approve, or Cancel at any stage.
- Spot drawer redesigned into a wider two-column modal: **workflow stepper at the top**, clean bordered meta grid, Details as a light key/value grid, single scroll (tabs removed), darker backdrop. **Timeline is a messages-style feed** (chat bubbles, your own entries right-aligned, dark-grey smaller text, full width). Script row gained a **Download** action. Page header band (title + subtitle + account) is now consistent with the other modules.
- List: **Show leads, Campaign second, brand logos removed**; **Due turns red** when within 3 days or past (ad-inserted). Execution desk logos removed and the Mark-live buttons realigned. Host view statuses relabeled **Sent → In review → Approved (green) → Aired**, and a show can now **Revise** a read.
- Make-good: reopening moves the spot into **With shows** with a clear toast instead of silently jumping.
- Network renamed **"Laugh Track Collective" → "All Things Comedy"**.
- Shell: removed the "Powered by SpotsNow" footer label from the sidebar. Known follow-up: module horizontal gutters differ (Network HQ 36px, Production 28px, Vetting ~16–26px) so page titles shift between modules — to be standardized to one gutter.

**Delivery agent (`acme-delivery.html`)**
- Compliance block now stays **collapsed unless a requirement actually fails** (a cross); "to check" alone no longer auto-expands it.

**Open decisions (for discussion):** Delivery spot drawer to reuse the Production modal, **ad-by-ad** (one line per read, delivery metrics on top); unify all conversations into the **per-record comments feed** and retire the separate show Inbox; rename "Scheduled" → "To send"; add an **agent-proposed make-good / reschedule** (approve in one click) for missed/past-due spots.

---


**What this is:** a code-level inventory of everything at `spotsnow.wiki/acme`, written so a Claude session (or an engineer) that can't open the gated page knows exactly what exists, how it behaves, and why. Each feature has a user story, the reason it exists, and a verdict for the **Creator edition** (a slim version for individual creators instead of networks).

**Source of truth:** `acme-os.html` (shell) plus the five modules it iframes: `acme-inventory.html`, `acme-vetting.html`, `acme-outbound-bw.html`, `acme-delivery.html`, `acme-brands.html`. About 11K lines total. Read on 11/09/2026 at commit `5c59103`.

**Verdict legend**
- **KEEP**: a solo creator needs this roughly as is.
- **ADAPT**: the job is real for a creator, but the shape has to change.
- **DROP**: only makes sense when you manage many shows, hosts or sellers.

---

## 0. Read this first

1. **Almost nothing is wired to real data.** Every module runs on seeded in-memory data and resets on reload. There's no persistence, auth inside the app, LLM call, email send, Apollo, Airtable, Salesforce or ad-server integration. The UI chips that say "CRM connected", "Salesforce connected" or "Verified · Apollo" are labels only.
2. **These things are real:**
   - One `fetch('/api/transcript')` call in Delivery pulls a YouTube transcript and finds where the brand is named (`runAgent` → `findAd`). It fails silently.
   - Client-side CSV parsing in the Outbound brand database (`dbUploadCsv`).
   - Real CSV download of a filled agency RFP form in Vetting (`downloadFilled`).
   - Clipboard copy, YouTube embeds at a timestamp, and opening LinkedIn/Canva URLs.
3. **The spec is the asset, not the code.** The prototype encodes many decisions from design-partner calls (North Station Media, VMG / Tacoma & Sydney). Rebuild against the behavior and rules in this doc, not the implementation.
4. **Four "agents"** sit in a white-label shell: Inventory, Vetting, Outbound, Delivery. Compliance and air checks were deliberately folded *into* Delivery ("delivery is the one question: did we deliver on spec, yes/no, and if not what's the make-good?").

---

## 1. Shell: Network HQ (`acme-os.html`)

Sidebar nav:
- **Platform:** Network HQ, Command Center (opens Delivery's overview).
- **Add-ons:** Inventory, Vetting Agent, Outbound, Delivery (sub-nav: Delivery, Campaign Portal).
- **Workspace:** Settings (dead link).
- **Footer:** "Powered by SpotsNow" (opens a SpotsNow pitch screen) and the user chip.

| Feature | What it does | Why it exists | Creator |
|---|---|---|---|
| White-label shell | Network's name and logo ("Acme Network OS"), SpotsNow attribution in the footer | Sell the OS to networks under their own brand | DROP (creators use SpotsNow-branded) |
| HQ stat strip | Total pipeline $123.4K, weighted pipeline $65K, open deals 10, avg time to respond 4 min ("down from 2 days"), RFP completion 1.3d ("down from 3 weeks"). All hardcoded. | Sells the ROI story to network leadership | ADAPT: "booked this month / open pipeline / reply time" |
| Agent cards | One card per add-on with a live stat and a Running status | Frames each module as an always-on agent: "You approve, they execute" | ADAPT (fewer cards) |
| Upsell strip | "Brand Safety Monitor", "Attribution & Reporting" as future add-ons | Expansion revenue | DROP for v1 |
| Needs your approval | Approval cards from agents (an RFP response, an outreach batch) with Approve & send / Review | Human-in-the-loop is the core trust promise: nothing sends without approval | KEEP |
| SpotsNow pitch screen | Same stats and cards, framed as "SpotsNow OS" | Sales demo mode | DROP |

**User stories**
- As a network owner, I want one home screen that shows pipeline and what each agent is doing, so I know where my revenue stands without opening four tools.
- As a network owner, I want a single queue of things that need my approval, so agents can do the work but nothing goes out without me.

**Dead code:** the shell still carries the old native Outbound table and drawer (`CONTACTS`, `renderProspects` returns early), plus an orphaned `showDeliveryBrands()`. The HQ "8 buyers drafted" stat no longer matches the Outbound seed (26 people).

---

## 2. Inventory agent (`acme-inventory.html`)

**Job:** answer "what's available, what's on hold, what's sold, and at what price" across every show, episode and ad position.

**Origin:** built for North Station Media (06/2026). Their rule: this is a sales tool only, not delivery reporting.

**Stack:** React 18 + in-browser Babel, seeded data, 12 broadcast weeks (Mon-Sun) from 06/01/2026.

### 2.1 Show picker
Select one show (Rogan, Armchair, Call Her Daddy, Huberman, Mel Robbins, SmartLess, Oprah), with episode count and content type.
- *Story:* As a network seller, I want to switch between shows so I can quote availability for whichever show a buyer asks about.
- *Why:* a network has many shows.
- **Creator: DROP.** One show, or one podcast plus one YouTube channel.

### 2.2 Availability header (`AvailabilityHeader`, `avail()`)
Four KPI tiles: Available Pre-Roll / Mid-Roll / Post-Roll / Total, each with "x% sold · y% on hold".
- Holds count as unavailable.
- A roll that's disabled for the show reads "Off".
- *Story:* As a seller, I want to see at a glance how much of the quarter is still open per position, so I know how hard to push and what to discount.
- **Creator: KEEP, but ADAPT** to forward-looking only (from today) and show dollars, not just percent. Today it counts the whole window, including the past.

### 2.3 Episode grid: a-la-carte view (`EpisodeGrid`)
- **Rows:** episodes grouped by month.
- **Columns:** Pre-Roll POS #1, Mid-Roll POS #1..N, Post-Roll POS #1.
- **Cells:** Available (dashed "+"), On hold (gray, sponsor plus "by {hear-back date}"), Sold (dark, sponsor plus flight range).
- **Flight merging:** consecutive episodes in the same position with the same sponsor and status merge into one block (`spansFor`), so a flight reads as one booking.
- *Story:* As a seller, I want a calendar of every episode by ad position so I can see exactly which slots are open and book them in one click.
- *Why:* North Station's model has episodes as rows and positions as columns. Slot 1 is premium. Post-roll is off by default; pre-roll is on but rarely sold.
- **Creator: KEEP.** This is exactly what a creator sells. Add YouTube integrated-ad placements, since today it's podcast pre/mid/post only.

### 2.4 Week grid: super unit view (`WeekGrid`)
Rows are broadcast weeks. Each cell rolls up a position across all of that week's episodes: sold / partial / hold / "Open week", plus "x/y eps sold".
- *Story:* As a seller, I want to sell a whole week of a position as one unit, so sponsors who buy the week (gambling) can be booked in one action.
- *Why:* two selling units, a-la-carte by episode and super unit by week. Gambling sponsors block whole weeks.
- **Creator: ADAPT** into "packages" (e.g. 4 episodes, a month, a series) instead of broadcast-week super units.

### 2.5 Slot editor drawer (`SlotEditor`)
- **Header:** show, roll and position, "(premium)" on mid POS 1, est. impressions per episode.
- **Status:** Available / On Hold / Sold.
- **Sponsor:** combobox over known sponsors; auto-fills category for known ones, "new sponsor will be saved" for unknown ones.
  - *Not implemented:* the sponsor list never actually grows.
- **Offered CPM:** prefilled from the rate card (`cpm[position-1]`).
- **Hear back by:** date, holds only.
- **Notes:** e.g. "Offered $42 net CPM, can drop to $38 or offer BOGO on week 2".
- **Hold banner:** promises the hold "surfaces on your weekly sales call". Not implemented.
- **Apply to:** this episode or the whole week.
- **Footer:** Clear / Save.
- *Story:* As a seller, I want to put a slot on hold for a sponsor with a price and a hear-back date, so verbal offers stop living in my inbox and I know when to chase.
- *Why:* captures deal state that lived in spreadsheets and email.
- **Creator: KEEP.** Add flat-fee pricing next to CPM (creators often price per episode). Add hold expiry and reminders, which don't exist today.

### 2.6 Show setup spreadsheet (`ManageShowsGrid`)
Editable grid with columns: CPM, impressions, delivery (Audio / Simulcast / Video), video %, audio %, releases/week, mid-roll slots (1-6), pre-roll on/off, post-roll on/off.
- **Editing:** drag-fill handle copies values down. Undo/redo is 100 deep.
- **Toolbar:** Add show, fake "Bulk CSV", Save (no-op).
- **Rules:**
  - Delivery type forces the audio/video split; simulcast keeps the two at 100.
  - Changing slot structure rebuilds every episode's slots and silently drops bookings in removed positions.
- *Story:* As network ops, I want to manage dozens of shows like a spreadsheet so setup changes take seconds, not a ticket.
- **Creator: DROP the grid; KEEP the fields** as a single "My show" settings form: positions per episode, pre/post on, cadence, audio/video split, rate card, average impressions.

**Rules worth preserving**
- **Par:** release frequency drives inventory (Mon-Sun broadcast week).
- **Impressions:** accurate impressions should come from a 3-4 week per-episode look-back, not YouTube's running total (from the North Station call; not implemented).

**Known gaps**
- No revenue math anywhere (no CPM × impressions per slot, no booked total).
- `buysWeek` exists on gambling sponsors but is never read.
- Pre/post-roll inherit the mid-roll slot-1 rate.
- Booking a week silently overwrites other sponsors already in that week.

---

## 3. Vetting agent (`acme-vetting.html`)

**Job:** "Turns any agency RFP into a priced media plan, vets brand fit and category exclusivity, returns it in their template."

**Stack:** React + in-browser Babel. Four tabs: Operator, Dashboard, Shows, Forms. Only the Thrive Cosmetics request is fully wired; Liquid Death, Rocket Money and HelloFresh are static previews.

### 3.1 Request inbox (Operator tab, left pane)
Searchable list of RFPs. Each row shows advertiser, stage, age and a vetted/requested count (green when complete).
- *Story:* As a network planner, I want every incoming RFP in one inbox with its stage, so nothing sits unanswered past the agency deadline.
- *Why:* one operator handles about 50 RFPs a month.
- **Creator: ADAPT** into a sponsor-inquiry list. Much lower volume.

### 3.2 Request intake card (`StageReceived`)
- Parsed request (copy: "Parsed from the ad server... Nothing goes out until you approve").
- **Asks:** host read, personal endorsement, social add-on, usage rights. Due date ("24 hours").
- **Collapsible details:** advertiser, campaign, agency, template.
- **Show list:** shows the AE selected, each with desired dates, episode count, DAI vs baked-in, and requested revenue.
- **Header:** "$X requested pipeline".
- *Story:* As a planner, I want the brand's asks, flight and deadline structured in one card, so I know exactly what I'm answering before anything goes out.
- **Creator: KEEP** the asks and deadline structure (creators get exactly these asks). **DROP** multi-show selection.

### 3.3 Pre-check (`StagePrecheck`)
Checks every requested show against three sources:
- category exclusivity ("Airtable")
- avails ("FlightPath")
- host history ("vetting knowledge base")

Results:
- Summary tiles: 11 clear / 2 category conflict / 2 sold out / 1 soft flag (hardcoded).
- Conflicts and sold-outs are filtered to "flagged to AE before commit", with the reason (e.g. "Beauty/Skincare exclusive, CeraVe booked through Aug 31").
- Soft flag: "historically said no, can re-ask".
- Rule: conflicts flag, they don't block.

- *Story:* As a planner, I want conflicts and sold-out shows caught before we pitch, so the AE never commits a dead deal and we never double-book a category.
- **Creator: KEEP** category exclusivity and avails against the creator's own calendar. **ADAPT** host history into "categories I won't read for" settings.

### 3.4 Host vetting emails (`StageVetting`)
- **Shared message:** editable, with `{{first_name}}` and `{{show}}` merge tags.
- **Custom emails:** tap a show to pull it out for its own message; seeded by `draftEmail()`, with a softer paragraph for soft-flag hosts.
- **Format:** subject prefix "AdApproval:" so replies thread back. Copy: "every email is one-to-one, never a blast".
- *Story:* As a planner, I want to get every host's yes/no on read, endorsement, social and usage rights in one pass, so I can price only what's actually approved.
- **Creator: DROP.** The creator *is* the host.

### 3.5 Sent list and replies (`SentList`)
- One row per show: Approved / Approved with conditions / Awaiting / Sent.
- Expanding a row shows the conditions, e.g. "no competing beauty brand that week", "min 6-episode commitment", "promo code required", "skincare line only".
- "Reminder auto-drafts at 24h" (copy only).
- *Story:* As a planner, I want each host's conditions captured as structured terms, so they carry into the quote and the IO.
- **Creator: DROP** the per-host tracking. **KEEP** the idea of structured conditions on a yes; creators attach the same kinds of terms.

### 3.6 Priced sheet and return (`StageSheet`, "Send RFP" drawer)
- **Table:** Google-Sheet-styled, with columns Show, Format, Avg Downloads, Audience, Position, Units, Net CPM, Net Cost, Exclusions/Notes.
- **Pricing:** rate card pre-fills every row. Net CPM is editable inline; cost = CPM × downloads × units / 1000, totaled live. Copy: "Pricing keeps a human touch."
- **Notes:** carry forward each host's conditions.
- **Not wired:** the template select and dropzone do nothing.
- *Story:* As a planner, I want a priced plan pre-filled from the rate card that I can override per row, so I answer in hours instead of weeks.
- **Creator: KEEP.** CPM × downloads × units with overrides is exactly a creator quote.

### 3.7 Dashboard (`ExecutiveView`, all hardcoded)
- **Tiles:** RFP turnaround 6.4h ("down from ~20h"), vetted pipeline $831K ("$502K inflation removed"), shows vetted per week 186 ("1 planner, not 2"), reply rate 82%.
- **Pipeline accuracy:** pitched vs vetted, per advertiser.
- **Host response-time leaderboard.**
- **Category exposure:** % booked per category.
- **ROI banner:** planner headcount.
- *Story:* As network leadership, I want pipeline counted only at vetted value, so forecasts stop being inflated by shows that were never going to say yes.
- **Creator: DROP** most of it. **ADAPT** category exposure into an exclusivity calendar ("I'm locked into skincare through March").

### 3.8 Shows tab (`ManageShowsView`)
- **Grid:** port of SpotsNow's `ManageShowsGrid`. Fields: CPM, impressions, delivery split, age, gender, HHI, location, category, type (Podcast / Radio / YouTube), promo codes.
- **Toolbar:** undo/redo, fake CSV, add show. Copy: "The single source of truth... every RFP fills straight from this data."
- *Story:* As ops, I want one show database that every RFP pulls from, so audience and pricing data is entered once.
- **Creator: ADAPT** into a single media-kit profile. The fields are right; the grid is not.

### 3.9 Forms tab: agency template library (`TemplatesView`, `TemplateDetail`, `TemplateUpload`)
- **Library:** 10 seeded agency RFP layouts (Oxford Road, Adopter, Horizon, AdResults, Amazon Ads programmatic, Hunter Blu intake, and others).
- **Canonical model:** one data model (`CANON`) with groups Show, Inventory, Pricing, Audience, Terms, Meta. "Every agency template is a view of these fields."
- **Mapping:** `autoMap()` maps any column header to a canonical field. `fillCell()` fills it from show data.
- **Detail view:** filled preview in the agency's exact layout, plus a field-matching table (Mapped / Review / Skipped).
- **Download:** real CSV.
- **Upload:** simulated ("Reading Veritone_Audio_Upfront_26.xlsx...").
- *Story:* As a planner, I want to return the agency's own spreadsheet filled in, so they can paste our plan straight into theirs.
- **Creator: KEEP, lower priority.** Creators who get agency RFPs have the same pain, less often.

**Bugs worth knowing**
- `autoMap` checks "male" before "female", so every % Female column maps to % Male.
- `fillCell` hardcodes promo THRIVE20, Megaphone, Podscribe, HHI $95K, SOV 18% and 12% discount for every show.
- Edits in Shows, the sheet and the mapping table don't flow anywhere else.
- Totals disagree: the sheet computes about $279K, the done screen says $208K.

**Never-rendered earlier design (worth keeping as spec):** a reply parser that reads a free-text host reply into ✓ / ✕ / ? per ask (Read / PE / Social). It catches a "yes" that only answered one of three questions and auto-drafts the follow-up. For a creator this becomes "parse the brand's reply / counter-offer."

---

## 4. Outbound agent (`acme-outbound-bw.html`)

**Job:** "You give it brands and the context. It finds the buyers, pulls their emails from Apollo, and drafts every LinkedIn note, email and one-pager."

**Origin:** a real client's prospecting workflow, scrubbed to Acme. The raw source is never published.

**Flow:** brand list (database or a run) → Next Up queue → expand a brand to its buyers → review drawer → mark sent → Follow Up / Sent / Archived.

### 4.1 New Brand Search Run drawer (`runAgent`)
**Inputs:**
- Campaign name.
- Brand chips: domain auto-resolved, since domain is the brand key. Paste-a-list is supported.
- "The pitch": talent/shows/content, moment/event, integration (supports a `[category]` token), objective.
- Target-role toggles: Marketing, Brand, Media Investment, Content, Digital, Partnerships.

**Footer promise:** "Every message waits for your approval before it sends. No unsubscribe footer, always comes from your inbox."

**Reality:**
- The Run button is a 1.5s fake progress bar.
- It does not add the entered brands or create contacts or drafts.
- Objective and role toggles are never read.
- Required asterisks are visual only.

- *Story:* As a seller, I want to give the agent a campaign, a brand list and my pitch angle, so it finds the right buyers and drafts personalized outreach while I do other work.
- *Why:* hooks should be "tied to the content, not our company stats."
- **Creator: KEEP** the concept (campaign = season / series / live event; talent = me). The implementation is entirely unbuilt.

### 4.2 Pipeline list (Next Up / Follow Up / Sent / Archived)
- **Columns:** Brand (category, buyer count) | Campaign (plus follow-up note) | Status (Ready / Sent / Follow up due) | Tag | Owner | actions.
- **Row actions:**
  - Mark done: strikes the brand and marks every buyer sent.
  - Kebab: set follow-up, archive, move to database, not relevant.
- **Follow-up popover:** Gmail-style snooze (Tomorrow / Later this week / Weekend / Next week / Pick a date).
- **Expanded row:** each buyer with email and a "verified" or "added by you" tag, a Message button, a per-person Mark sent, and an "Add a buyer" inline form.
- **Date-range filter.**
- *Story:* As a seller, I want an inbox-zero loop for outreach (who's next, who needs a follow-up, who's done), so no prospect falls through.
- **Creator: KEEP** the rail, follow-up snooze, mark sent and add-a-buyer. **DROP** Owner (no team). **ADAPT** Tags (user-defined, optional).

### 4.3 Brands database
- **Purpose:** every known brand, un-worked until pulled into the pipeline.
- **Filters:** New / In pipeline / Not relevant / Everything.
- **Adding brands:** add manually, or upload CSV (real parsing).
- **Bulk actions:** Not relevant / Delete / "Send N to Next Up".
- **Promotion:** promoting fabricates two placeholder contacts plus template drafts.
- **Source badges:** Search run, Magellan, HubSpot, LinkedIn, SellerCrowd, ChatGPT, Manual, CSV.
- *Story:* As a seller, I want a wishlist of brands I can triage and promote into active outreach, so sourcing and working leads are separate steps.
- **Creator: ADAPT** into a simple wishlist. Replace network sources with "brands sponsoring shows like mine" (SpotsNow lookalike data).

### 4.4 Message templates and voice
- **"Voice & rules" prompt:** the effective drafting spec. Warm, specific, short. Open with a brand signal. Tie it to talent, moment and integration. Never lead with company metrics. LinkedIn notes ≤300 characters. No unsubscribe footer. End on a light ask.
- **Templates:** five seeded frames (Signal + integration, Talent-led, Activation-led, Follow-up 1 nudge, Follow-up 2 final), with `{{first_name}} {{brand}} {{talent}} {{moment}} {{integration}} {{signal}}` variables.
- **Not wired:** neither the prompt nor the templates drives any draft.
- *Story:* As a seller, I want the agent to write in my voice and my frames, so drafts need a light edit, not a rewrite.
- **Creator: KEEP** (must actually drive generation). For creators, audience size often *is* the pitch, so the "don't lead with stats" rule partly flips.

### 4.5 Canva one-pager templates
- **Library:** five templates (Show spotlight, Talent-led, Seasonal-tentpole, Category exclusivity, Network overview).
- **Claimed behavior:** the agent picks one per brand and swaps in logo, hook and show data.
- **Actual behavior:** opens the template link only. Nothing is generated.
- *Story:* As a seller, I want a branded one-pager auto-made per prospect, so every pitch has a leave-behind.
- **Creator: ADAPT** into one auto-filled media kit (show stats, audience, rate card). Drop "Network overview" and "Category exclusivity".

### 4.6 Review drawer (`openReview`)
- **Contact:** email (copy), LinkedIn link, role match.
- **Grading:** rationale.
- **Drafts:** hook (with confidence tag), LinkedIn note (300-character counter), email subject and body (copy).
- **One-pager:** Change template / Open in Canva.
- **Send:**
  - Real: "Copy note & open LinkedIn".
  - Dead: Send email, Mark LinkedIn sent, Auto follow-up, Regenerate ×3.
- **Personalization:** a first-name swap only; all buyers at a brand share one draft.
- **Not saved:** edits are lost when the drawer closes.
- *Story:* As a seller, I want to review, tweak and send each message from my own inbox, so outreach stays personal and I stay in control.
- **Creator: KEEP.** Real send-from-inbox (Gmail/Outlook draft or send), real regenerate and real auto follow-up are the build.

**Signal types (best kept spec, from the older `acme-outbound.html`)**
- Lapsed category exclusivity.
- Category open on a show.
- Lookalike shows bought last quarter.
- Lapsed sponsor re-entering.
- Budget re-up.
- Live RFP in flight.
- Specific open inventory ("mid-roll #2 opens Jul 21").

For creators, **lookalike buys and lapsed sponsors re-entering** are the strongest hooks. The rest are mostly network concepts.

**Never-rendered grading (keep as spec):** A+ = already buying your category + audience maps to a named show + inventory open now + relationship.
- **Creator: ADAPT** to "already sponsors creators in my niche" + "audience match to my show".

---

## 5. Delivery agent (`acme-delivery.html`): the biggest module

**Job:** one question per campaign: *did we deliver on spec, yes or no, and if not, what's the make-good?*
- Air checks and compliance live here, not in a separate tab (founder decision, 10/2026).
- The agent "has already run by the time you look": it auto-runs 900ms after load.

**Views:** Command Center, Delivery, Campaign Portal, Shows, Settings. `TODAY` is hardcoded to 08/17/2026.

### 5.1 Command Center (`RENDER.overview`)
"The glance. Three numbers, the next three things, one thing worth knowing."

**Header pills:**
- "Agent checked 2h ago".
- "N need you".

**Ask box (`answerQuery`):** regex intent matching, not an LLM. It answers:
- "Is Brand X on Show Y on track?" (day X of 30, raw vs curve %, projected %, verdict)
- make-goods
- behind pace
- check-ins and notes
- copy pipeline
- guarantee too high
- show stats
- brand projections

Answers carry jump buttons and stack as a thread.

**Pinned notes and check-ins:** deal notes and due check-in dates ping until cleared. Each has snooze (2 days) and dismiss.
- *Why:* from the VMG call: ops deleted notes weekly by hand.

**Reminders:** free-text, optionally linked to a view.

**KPI tiles:** Needs you, Make goods open, Campaigns under.

- *Story:* As ops, I want to open one screen and see the three things that need me today, so I'm not hunting across tabs.
- *Story:* As ops, I want a campaign check-in date that keeps pinging until I clear it, so promised follow-ups with brands actually happen.
- **Creator: KEEP** notes, check-ins, reminders and the Needs-you count. **ADAPT** the ask box to "my sponsors" only.

### 5.2 Delivery list (`RENDER.delivery`)
**Tabs:** Needs you, All flights (By campaign / By episode), Make goods.

**Filters:** search, show, time, status.

**Row (`flightRow`):**
- **Ad:** Brand on Show.
- **Day:** X/30.
- **Ran:** a timestamp button that plays the read. Otherwise "due", "Overdue" or "Make good" / "Bonus".
- **Delivered:** with a "vid / aud" split for simulcast.
- **Pacing:** bar with solid = delivered, faded = projected, tick at 90%.
- **CTA:** In progress / Review / **Make good**. Only Make good is dark: "the only thing worth shouting."
- **Compliance dot:** red when anything fails. "A legal miss never hides behind a green pacing number."
- **⋮ menu:** open, hear the read, set up make good, archive.

**Needs you collects:**
- missed episodes
- reads needing a make-good
- open make-goods
- downloads requested
- copy not in / CTA missing / copy unopened
- closed-out but not marked complete

Empty state: "Nothing needs you, every flight projects over the 90% line."

- *Story:* As ops, I want one flat list of every read that needs a human, so I can clear delivery issues before a brand notices them.
- **Creator: KEEP.** This is the creator's to-do inbox. Drop the show filter and the "on Show" label.

### 5.3 Air-check agent (`runAgent`, `findAd`, `playClip`)
- Scans each show's channel on a per-show cadence (12/24/48h).
- Finds the episode and timestamps the ad. The real path is the transcript API plus a brand-name search; the rest is seeded.
- Marks reads verified. Flags episodes that didn't post as **missed**.
- `playClip` opens a YouTube embed at the ad timestamp.
- *Story:* As ops, I want the agent to find every aired read, timestamp it and confirm it matched the brief, so nobody spends two days a week listening to episodes.
- *Why:* replaced North Station's ad-ops lead's ~2-day weekly manual listening. Hosts no longer submit timestamps; air checks are pulled automatically.
- **Creator: KEEP.** This is the core value. For a creator it's proof of delivery, generated automatically.

### 5.4 Spot record drawer (`openSpot`)
**Before air:**
- **Airs:** date, plus missed state.
- **Guarantee:** with the 90% line.
- **Check-in day.**
- **Ad copy status:** Not in yet / needs CTA / sent, unopened / opened / confirmed.
- **Deal details:** placement, promo code, offer, landing link, air-check schedule.
- **"What the host reads":** the full script.
- **Next avails:** the show's next episodes.

**After air: two panes.**
- **Left:** campaign delivery bar, then one row per read:
  - impressions and overall score
  - passed / pending
  - editable video link (re-verifies on paste)
  - open / copy link and ad time range
  - for simulcast, an audio filename plus ↓ MP3 ("the feed can carry dynamic ads, so we hand over the file, not the link")
  - "Copy all" deliverables
- **Right:** "Deal delivery" chart (solid to today, dashed projection to day 30, goal line at 90%, one line per episode), then the **Ad scorecard** for the selected read, then the **compliance block**.

**Footer, contextual and in priority order:** Nudge show + Reschedule (missed) → Set up make good (short) → Open make good → Send delivery report (closed out) → Mark complete → See in report.

- *Story:* As ops, I want every deliverable for a read (link at timestamp, MP3, script, score, compliance) on one page, so I can answer any brand question in seconds.
- **Creator: KEEP.** Drop the show dimension.

### 5.5 Compliance block (`complianceItems`, `complianceBlock`)
**Checklist per read, built from the brand's brief:**
- each required talking point
- CTA read as written
- promo code read
- placement
- on-length
- fresh read (not recycled)
- manual on-screen items: logo, lower-third, landing link in show notes

**Grouping:** themes are Script & claims / CTA & links / Timing & placement / On-screen placements.
- A clean theme collapses to "N/N".
- A flagged theme opens red.
- On-screen items sit gray as "to check", with Verify / Verify all. The transcript can't confirm visuals, so they're pending, not failures.

**Other controls:**
- Operator can click any row to override met / not met.
- Escalation stepper (Flagged → Host notified → Make-good read → On brand report). Static.
- "Draft host flag", "Download air check" (toasts only).

- *Why:* "I care about what's wrong, not what's right; not 50 units" (North Station feedback). Collapsed by default, auto-opens only on a miss.
- *Story:* As ops, I want every read checked against the brand's required lines, CTA, code and disclaimers, with only the misses surfaced, so legal problems get fixed before the brand finds them.
- **Creator: KEEP** as a self-check: "did my read hit every point, is the link in the description, did I say the disclaimer." **DROP** host escalation.

### 5.6 Ad scorecard (`scorecardFor`, `adScorecard`)
Ported from the real SpotsNow Ad Scorecard (community-web `campaign-ads-tab.tsx`):
- Overall ring plus a one-line summary.
- Tiles: Ad Length (s), Ad Load (%), Read (Pre/Mid/Post), Place (ordinal).
- Sub-scores: Ad Length, Personalization, Positioning, Share of Voice. Bands: Great ≥85, Good ≥70, Okay ≥50, Bad <50.
- **In the prototype, scores are seeded pseudo-random values from the spot id.** A real build needs ad length from timestamps, ad load from the break, position in the break, and an LLM judgment for personalization.
- Internal only.
- *Story:* As ops, I want an objective quality score for each read, so I can coach hosts and defend quality to brands.
- **Creator: KEEP** as private coaching ("your reads score low on positioning; try mid-roll"). Never on the brand view.

### 5.7 Delivery math (the rules engine)
**Delivered:**
- `delivered(s)` = YouTube views + audio downloads.
- **90% of guarantee = full delivery** (IAB); over 100% = bonus. The window is 30 days.

**Per-show view curves** (fast / quick / medium / steady / slow):
- Each curve is the cumulative share of the 30-day total by day.
- Projection = delivered so far ÷ curve %.
- Each show gets its own **check-in day**, the first day the curve reaches 90%: fast = 3, quick = 6, medium = 10, slow = 13, steady = 14. Not a fixed day-10 rule.
- The comment claims the agent refits curves from every verified read; in the prototype they're static.

**Verdicts, in order:**
1. Awaiting episode.
2. Waiting on downloads.
3. **Too early to call** (before the check-in day and under 45% of curve).
4. Soft verdicts before the check-in day: Tracking over / Tracking to clear 90% / Tracking light.
5. Firm verdicts after: Delivered + bonus / Full / **Short**.

Only a firm "short" raises a make-good.

**Deal-level rule:** one flight over covers another flight under (`dealShort`). Make-goods are called at the deal, not per read.

**Other formulas:**
- Shortfall = guarantee − projection.
- Make-good value = shortfall × CPM.
- Bonus value = guarantee × CPM.
- Paid fill rate = paid ÷ (paid + free).
- **Guarantee advice:** if a show has ≥2 projected reads and ≥1 short, suggest dropping its guarantee to 95% of average projection.

**Why:** from the VMG calls. Early reads are never shown as "behind" (internally "too early to call", externally "just live / building").

- *Story:* As ops, I want each read projected on its own show's view curve and called only once it's statistically safe, so I don't panic brands about day-2 numbers or miss real shortfalls.
- **Creator: KEEP all of it.** The creator's own channel gets its own curve. **ADAPT** guarantee advice to "your guarantee is set above what you actually deliver" (very valuable for creators who over-promise).

**Known inconsistencies**
- `dealSummary` marks "full" at 100% of guarantee, not 90%.
- `needsMakegood()` ignores the deal-level rule.
- A cancelled spot still counts toward deal state.

### 5.8 Make-good and bonus drawer (`openMg`, `commitMg`)
**Steps, in this order:**
1. Date from open avails (full slots disabled) or a custom date.
2. Position (Pre / Mid / Post), defaulting to the original's.
3. Optional editable drafts to the host and the brand.
4. "Show notified" / "Brand notified" toggles.

Notes:
- **Writing it requires only a date and a position.** Notifications are "guidance, not a gate" (VMG: "notified", not "approved").
- **Bonus spots** ($0 reads to lift performance) use the same flow, tracked "so the inventory doesn't vanish". They were more common than make-goods at VMG and untracked in Booster.
- **Footer:** Close / Paid media instead / Confirm. Confirming creates a new scheduled spot.
- `createBonus` has no UI entry point; only seeded bonuses exist.

- *Story:* As ops, I want to book a make-good in two clicks (date, position) and optionally notify both sides, so short campaigns get fixed the same day.
- **Creator: KEEP, simplified.** Brand leg only, no host leg, no rev-split language, no per-show auto/ask policy.

### 5.9 Make goods tab (`makeGoodsPanel`)
- **Tiles:** Given away ($ and impressions), Paid fill rate, Still open.
- **Rows:** shortfall or bonus value, with state or next action.
- **Cost by show:** with a "Guarantee too high, drop to X" button.
- *Story:* As network leadership, I want to see what we're giving away in make-goods and bonuses, so I can fix guarantees that are set too high.
- **Creator: ADAPT** to "what I comped this quarter" at my own rate. **DROP** cost-by-show.

### 5.10 Paid-media request (`paidMediaForm`)
- "GROWTH project request": route a shortfall to paid media instead of a free read.
- **Fields:** budget, scope, YouTube asset, video upload, dates, audiences.
- *Story:* As ops, I want to offer a brand paid amplification instead of another free read, so make-goods don't eat sellable inventory.
- **Creator: DROP** (needs a network growth team). At most, ADAPT to "offer a boosted post instead."

### 5.11 Missed episode flow (`rescheduleSpot`, `cancelRead`)
**Reschedule is the default:**
- Pick from the next 8 episodes; full ones are disabled.
- The slot is flagged so it can't be double-sold.

**Cancel is the fallback:**
- Confirm step: "Was booked for / Guarantee released / Slot returns to avails".
- *Why:* commit "missed episode → reschedule-first flow, cancel as fallback."
- *Story:* As ops, when a show misses an episode, I want to move the read to the next open episode in one step, so the brand's flight stays whole.
- **Creator: KEEP.** Creators skip and delay episodes; sponsors need a clean reschedule.

### 5.12 Campaign Portal index (`renderDealIndex`)
- **Filters:** Live (default "for speed") / Upcoming / Complete / All / Brands.
- **Controls:** search, brand picker, sortable columns.
- **Row:** Brand · title, shows, flight dates, status (problem states bolded), Requirements link, pacing bar with a 90% marker, "X of Y".
- **Brands tab:** groups deals by brand.
- **"Campaign requirements" button:** opens `acme-brands.html` in a drawer.
- **Hierarchy:** brand → deal → report (VMG decision). Reports, guarantees and notes live at the deal.
- *Story:* As ops, I want every deal listed with its pacing, so I can open any brand's report in one click.
- **Creator: KEEP** the deal list (creators run several sponsors). **DROP** the Brands grouping tab.

### 5.13 Brand-facing deal report (`openDeal` → `dealReportHTML`)
The most important artifact: a big slide-in "consumer-grade" report the brand sees via a share link.

**Hero:**
- Brand cover and status pill (Delivered / Delivered + bonus / On track / Scheduled / Tracking under).
- Operator actions: Send to brand, Share link (preview at `acme.live/{brand}-{deal}`), Download PDF (toast).

**Notes:**
- **Campaign note:** editable by the operator, a read-only callout for the brand.
- **Per-episode notes:** same pattern.

**Report switches:** Delivery chart on/off, What's next on/off. These apply to the share view.

**Metric selector:** "Impressions + audio" vs **"YouTube engaged views"** ("how YouTube inventory is bought now"). The brand sees "Measured by".

**Tracking block:**
- Headline delivered number of booked.
- % pill.
- Chips: Delivered CPM, YouTube reach, Audio reach, Verified reads x/y.
- Delivery chart: Delivered / Where it lands / Goal.

**What's next:** upcoming scheduled reads and make-goods/bonuses (framed as "no charge").

**Every read:**
- Collapsed card: show, episode, length, booked/aired dates, Verified badge, delivery % ring.
- Expanded: YouTube thumb or audio player with the ad segment highlighted, Watch on YouTube, ↓ MP3, **conversion pixel** (paste a snippet → "Pixel live"), the ad copy.

**Rule: positive-only.** "This is going to the brand; they don't want to see bad quality." No grades, scores or compliance on the brand view.
- **Violated today in two places:** the hero can show "Tracking under" in red/orange, and read cards can show an orange "Make-good" label.
- Stale copy: "tap a read for its scorecard."

- *Story:* As a brand, I want a live link showing what's aired, how it's delivering and what's coming next, so I never have to email for a status update.
- *Story:* As ops, I want to add a campaign note and per-episode notes that the brand sees, so the report tells the story, not just numbers.
- *Story:* As ops, I want to hide the chart or upcoming reads per report, so I control what each brand sees.
- **Creator: KEEP. This is the creator product's hero feature.** A creator sending sponsors a live, positive, verified proof-of-delivery link is the wedge. Drop "N shows on Acme Network" and multi-show aggregation.

### 5.14 Shows (`RENDER.shows`, `renderShowPage`)
**Grid fields:** CPM, impression guarantee, releases/week, ad positions, delivery type, audio-number source (auto from host / request creator / n/a), scan cadence, rev share %, make-good policy (auto / ask first).

**Grid controls:** drag-fill, add/delete show (blocked if it has spots). Bulk CSV and Export .xlsx are toasts.

**YouTube connect per show** (`ytAuthModal`):
- **Not connected:** compose an invite to the creator with a link; Send.
- **Pending:** Resend.
- **Connected:** Disconnect.
- Preview of the Google consent screen listing four read-only scopes: engaged views, watch time, CTR, traffic sources.

**Show page:**
- KPIs: guarantee, check-in day, live reads, **owed to show** (gross × 0.85 × rev share).
- **Internal admin note** ("the show and brands never see this").
- Setup card.
- Pacing card: % of views in 48h and day 7, why the call day is N, short flights, "drop guarantee to X", next avails.
- Live and booked reads.

- *Story:* As ops, I want each show's channel connected for real engaged-view data, so YouTube reads are graded the way buyers now buy them.
- **Creator: ADAPT** the show page into "My channel" (rate, guarantee, positions, cadence, view curve, avails). **KEEP** YouTube connect, but the creator authorizes directly with no invite step. **DROP** rev share, owed-to-show, make-good policy and the multi-show grid.

### 5.15 Settings (static)
Shows the workspace name and sender address, the delivery rules (90% IAB, 30-day window, per-show check-in) and the data sources.
- Contradiction: "every 6h" vs per-show 12-48h.
- Unreachable when embedded.
- **Creator: ADAPT** (delivery rules plus connected accounts).

**Dead code in Delivery:**
- `openRead`, transcript block, `createBonus` (no entry point).
- `chaseDownloads`, `markCopy`, `nudgeShow`. As a result, "waiting on downloads" and the copy-pipeline items sit in Needs you forever with no action to clear them.
- An editable timing-correction UI (removed).
- Lots of dead CSS from an earlier brand report that showed per-read grades to brands. It was deliberately removed.

---

## 6. Brands: campaign requirements (`acme-brands.html`)

**Job:** set each brand's compliance rules once; every read in Delivery is checked against them.

**How you reach it:** from Delivery's Campaign Portal. Open "Campaign requirements" for the list, or a deal's "Requirements" link for a single brand (`?brand=X`).

**Stack:** vanilla JS.

### 6.1 Brand list (`renderBriefs`)
- Compact expandable rows: logo, name, category, one-line summary (e.g. "CTA verbatim · 4 talking points · Mid-roll · 60 seconds · disclaimer"), Edit, chevron to the full rule list. A red "verbatim" pill marks strict rules.
- **Generic template row:** sits at the **bottom**, de-emphasized (founder: default-on-top "is terrible"). It's described as a baseline, but in practice it's only copied into new brands, never inherited live, and it can't be edited.
- *Story:* As ad ops, I want each sponsor's must-says in one list, so anyone checking a read knows exactly what "on spec" means for that brand.
- **Creator: KEEP.**

### 6.2 Requirement types (`REQ_TYPES`)
- CTA read verbatim (strictable)
- Required talking point
- Ad position
- Read length
- Fresh read each week
- Legal / brand disclaimer (strictable)
- CTA URL in description
- Social media mention
- Custom (strictable, free text: "describe what the agent should check for")

The seeded brands show real-world rules:
- DraftKings 21+ disclaimer verbatim ("a flubbed disclaimer voids the read").
- AG1 "fresh read every week, no recycled audio".
- BetterHelp "not a crisis line".

**Creator: KEEP.** The URL-in-description and social types matter even more for YouTube creators.

### 6.3 Add / edit brand (`openBuilder`, `saveBrand`, solo inline edit)
- **Fields:** name (required), category.
- **Requirement rows:** type dropdown, text, verbatim checkbox, remove, add.
- **Defaults:** a new brand starts from the generic template.
- **Solo mode:** inline edit on the deal's requirement view.
- **Bugs:** `saveBrand` forces CTA-verbatim on, wipes don'ts, and throws a console error (calls a dead `renderReview`). Edits are lost when the Delivery drawer closes, since the iframe is recreated.
- **Creator: KEEP.**

### 6.4 Upload IO & talking points → auto-map rules (`openUpload`, `simulateMap`, `soloMap`)
- **Promised:** drop the insertion order and talking-points doc; the agent extracts the CTA, required points, position, length and disclaimers into rules, which you review before saving.
- **Actual:**
  - List mode always produces the same hardcoded "PrizePix" brand with 9 rules.
  - Solo mode shows a success banner and changes nothing.
  - No file input, no parsing.
- *Story:* As ad ops, I want to drop in the IO and talking points and get the rules filled in, so setting up a new sponsor takes a minute instead of re-typing a PDF.
- **Creator: KEEP, high priority.** Every creator gets an IO and a talking-points doc from every sponsor. Real document parsing + LLM extraction here is one of the strongest creator wedges.

**Dead code worth reading as spec:** the old standalone "Air Checks" module is still in this file:
- an overview with KPIs and a review queue ranked by confidence
- a scorecard grid
- a detail with brief-vs-aired
- an outbox of host flag emails and weekly brand recaps

Rules worth preserving:
- **Confidence:** ≥85 auto-clears, 70-84 spot-check, <70 human listen.
- **Fresh read:** audio fingerprint "97% match to last week" = recycled.
- **Broadcast window:** posted inside the Mon-Sun week before Sun 10 PM ET.
- **CTA URL:** checked separately in the YouTube and audio descriptions.
- **Schedule:** grading every Monday 8 AM ET.

---

## 7. Cross-cutting rules (the product's "constitution")

These recur across modules and came directly from design-partner calls. Keep them in the Creator edition.

1. **Human approves, agent executes.** Nothing sends on its own. Approval is guidance, not a gate, where the founder said so (make-goods need only a date and a position).
2. **Brand-facing = positive-only.** Never show internal grades or scores to a sponsor.
3. **90% of guarantee is full delivery; over 100% is bonus; 30-day window.** Called at the deal level, not per read.
4. **Never call early.** Each channel has its own view curve and check-in day. Before that it's "too early to call" internally and "building" externally.
5. **Domain is the brand key.**
6. **Show what's wrong, not what's right.** Clean items collapse; misses auto-open.
7. **One flat "Needs you" list** instead of sub-tabs.
8. **Reschedule before cancel.**
9. **Bonus spots are first-class**, tracked like make-goods.
10. **Copy style for drafted messages:** warm, specific, short, American spelling, no em-dashes, soft ask, from your own inbox, no unsubscribe footer.

---

## 8. Creator edition: recommended slim-down

### The core shift
A network sells *other people's* shows and polices hosts. A creator sells *their own* show and has to **prove delivery to sponsors**.

The creator product collapses four agents into one loop around a single **Deal** object. Today Inventory, Brands and Delivery don't share data: Inventory's sponsors and Brands' brands are separate lists.

```
Deal = sponsor (domain) + slots/package + price (CPM or flat) + hold/hear-back
     + requirements (from IO) + aired reads (air check) + report link
```

### V1 scope (in priority order)
| # | Feature | Comes from | Notes |
|---|---|---|---|
| 1 | **Live sponsor report link** (positive-only, verified reads, chart, what's next, notes, engaged-views metric, MP3/YouTube deliverables) | Delivery 5.13 | The hero feature and the wedge |
| 2 | **Air-check agent** (find the read, timestamp it, verify against brief, flag missed episodes) | Delivery 5.3 | The one real API path already exists (`/api/transcript`) |
| 3 | **Requirements from IO upload** (parse IO + talking points → checklist) and **compliance self-check** per read | Brands 6.4, Delivery 5.5 | Make the parsing real |
| 4 | **Pacing on my own view curve** with the 90% rule, check-in day, too-early-to-call | Delivery 5.7 | Needs YouTube Analytics connect (5.14) |
| 5 | **Needs-you inbox** + check-ins + reminders | Delivery 5.1-5.2 | |
| 6 | **Make-good / bonus / reschedule** (brand leg only) | Delivery 5.8, 5.11 | |
| 7 | **Ad-slot calendar** (episodes × positions, hold/sold, CPM or flat, hear-back date, packages) | Inventory 2.3-2.5 | Add YouTube integrated placements |
| 8 | **Media kit / channel profile** (one form, not a grid) | Vetting 3.8, Inventory 2.6 | |

### V2
- **Sponsor prospecting:** wishlist → drafted pitch in my voice → send from my inbox → follow-up snooze. Seed it with "brands sponsoring shows like mine" (Outbound 4.1-4.6).
- **Category exclusivity calendar** + conflict check on new inquiries (Vetting 3.3).
- **Quote builder** (CPM × views × units with overrides; Vetting 3.6) and agency-RFP fill (Vetting 3.9).
- **Private ad scorecard coaching** (Delivery 5.6).
- **Guarantee advice:** "you're promising more than you deliver."

### Drop entirely
- White-label shell.
- Multi-show grids and show picker.
- Host vetting emails and per-host reply tracking.
- Owner assignment.
- Rev share and owed-to-show.
- Per-show make-good policy.
- Paid-media/GROWTH form.
- Pipeline-accuracy and host leaderboards.
- Ad-server / Airtable / Salesforce sync chips.
- Network one-pager templates.

### What has to be built for real (none of this exists)
- Persistence and auth.
- YouTube Analytics OAuth (engaged views).
- Podcast host stats (downloads).
- Transcript/audio-based ad detection and fingerprinting.
- LLM extraction from IO PDFs/DOCX.
- LLM drafting from a voice prompt.
- Gmail/Outlook send.
- Email lookup (credit-metered).
- Share-link hosting.
- Real scorecard inputs.

---

## 9. File map for engineers

| Module | File | Lines | Stack | Key functions |
|---|---|---|---|---|
| Shell | `acme-os.html` | 988 | vanilla | `switchView`, `showDelivery` |
| Inventory | `acme-inventory.html` | 1,027 | React + Babel | `EpisodeGrid`, `WeekGrid`, `SlotEditor`, `ManageShowsGrid`, `avail`, `spansFor` |
| Vetting | `acme-vetting.html` | 2,044 | React + Babel | `OperatorView`, `StagePrecheck`, `StageVetting`, `StageSheet`, `TemplatesView`, `autoMap`, `fillCell`, `downloadFilled` |
| Outbound | `acme-outbound-bw.html` | 1,773 | vanilla | `runAgent`, `renderProspects`, `openReview`, `followDatePopover`, `dbUploadCsv`, `fillLeadDraft` |
| Delivery | `acme-delivery.html` | 3,219 | vanilla | `runAgent`, `workList`, `flightRow`, `openSpot`, `projection`, `verdict`, `dealSummary`, `openMg`, `dealReportHTML`, `complianceItems`, `scorecardFor` |
| Brands | `acme-brands.html` | 1,116 | vanilla | `renderBriefs`, `renderSoloBrief`, `openBuilder`, `saveBrand`, `REQ_TYPES` |

**Access:** `/acme` and every module are behind Google SSO (SpotsNow team tier) in `middleware.js`, **except `acme-brands.html`, which is currently publicly reachable** (it's not in the gate list).
