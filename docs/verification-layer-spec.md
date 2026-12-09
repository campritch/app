# SpotsNow Verification Layer - Spec v0.1

Status: draft for review (v0.2: baked-in and dynamically inserted reads are both in v1). Scope: podcast and YouTube host-read placements. Newsletter and short form reuse the same model with different evidence sources.

Companion prototype: `endpoint.html` (Verify and Receipts steps).

## 1. What this is

The verification layer is the part of the endpoint that proves a booked placement happened as sold, and decides what gets charged. It is the reason an agent can buy creator inventory without a human checking the work.

One rule holds the whole thing together:

> **Money releases to the creator only when the release checks pass. Every check has evidence an agent can read and a defined money consequence when it fails.**

Design principles:

1. **Checks are data, not reports.** Each check returns a status, evidence links and a remedy. No PDFs, no "trust us".
2. **Every failure has a default outcome.** Nobody negotiates a make-good by email. The remedy is set at booking.
3. **The buyer never pays more than the locked price**, and never pays for what was not delivered.
4. **Automatic first, human second.** A person is asked only when a check is ambiguous or a remedy needs a choice.
5. **Measured results feed the catalog.** Every check outcome updates the creator's reliability numbers (accept rate, delivery vs estimate, compliance rate).

## 2. The eleven guarantees

Each of the marketer's user stories maps to one check.

| # | User story | Check key | Stage | Release check |
|---|---|---|---|---|
| 1 | The show is credible and will do a good job | `credibility` | Before booking | No (gates listing) |
| 2 | Brand safety is covered | `brand_safety` | Before booking + after air | Yes (post-air part) |
| 3 | I pay the right price for each placement | `price` | Before booking | No (locks price) |
| 4 | Tracking is set up correctly, or I am not charged | `tracking` | Before air | Yes |
| 5 | A reschedule still fits my campaign | `schedule` | Before air | No (gates the move) |
| 6 | A cancellation is taken care of | `cancellation` | Before air | No (releases the hold) |
| 7 | My talking points were read correctly | `read` | After air | Yes |
| 8 | The right link is in the show notes | `link` | After air | Yes |
| 9 | The impressions I pay for were delivered | `delivery` | After air (30 days) | Yes (sets the amount) |
| 10 | Under-delivery gets a make-good | `makegood` | Money | Outcome of `delivery` |
| 11 | I pay on the terms I want | `terms` | Money | Governs timing |

## 3. Objects

```
Booking            one buyer order, has a spend cap and payment terms
  Line             one placement on one run date
    Check[]        one per guarantee, with status + evidence + remedy
    Hold           funds reserved at accept
    LedgerEntry[]  what was actually charged, refunded or released
```

### Check

```json
{
  "key": "read",
  "stage": "post_air",
  "status": "pass | fail | fixed | pending | waived | not_applicable",
  "checked_at": "2026-12-15T14:02:00Z",
  "method": "transcript_match",
  "confidence": 0.94,
  "evidence": [
    { "type": "audio_clip", "url": "https://proof.spotsnow.io/...", "start_sec": 872, "end_sec": 934 },
    { "type": "transcript", "url": "https://proof.spotsnow.io/..." }
  ],
  "findings": [
    { "requirement": "promo_code", "expected": "PRIZE25", "found": true }
  ],
  "remedy": { "type": "re_read | pro_rata | no_charge | fix_request | replace | none", "due": "2026-12-17T14:02:00Z" },
  "resolved_by": "auto | creator | buyer | spotsnow_ops"
}
```

Low-confidence results (proposed: under 0.8) go to a human review queue before they affect money.

### Line states

```
held -> pending_creator -> accepted -> ready (pre-air checks pass) -> aired
     -> verifying -> settled
```

Side exits: `passed` (creator declined, $0), `cancelled_by_creator` ($0, replaced), `cancelled_by_buyer` (terms apply), `blocked` (pre-air check failed, does not go live).

## 4. The checks

Thresholds below are proposed defaults. They should be fields on the placement's terms so a creator or buyer can see them before booking.

### 4.1 `credibility` - the show is credible

- **When:** at listing, refreshed monthly. Blocks a placement from being bookable.
- **Evidence, podcast:** downloads from a connected hosting platform or a measurement prefix. Self-reported numbers are listed as `unverified` and cannot be instant-booked.
- **Evidence, YouTube:** channel connected by OAuth for average views on the last 10 long-form videos; public view counts as a fallback.
- **Also:** fraud screen (download spikes, geography mismatch, view-to-engagement ratio), and the creator's own record on SpotsNow: accept rate, delivery vs estimate, compliance rate, sample size.
- **Output:** `verified | partner_reported | unverified`, plus the measured numbers shown in the catalog.
- **On fail:** not bookable. No money involved.

### 4.2 `brand_safety`

- **Before booking:** show-level category and keyword screen against the buyer's exclusion list (set once on the account). A blocked show never appears in search for that buyer.
- **After air:** the aired episode's transcript is screened for the same exclusions, with attention to content near the ad.
- **On pre-book fail:** filtered out.
- **On post-air fail:** flagged to the buyer with the clip. Default remedy: no charge for that line. This one needs a human decision because severity varies.

### 4.3 `price` - the right price

- **When:** at hold. The price is locked for the hold period (proposed: 72 hours).
- **Evidence:** the locked price next to three references: the creator's rate card, any registered deal the buyer already has with that creator or network, and the category CPM range from SpotsNow bookings.
- **Rules:** the buyer's own deal always wins. The charge can never exceed the locked price. If the same slot is sold by several sources, the cheapest verified source is routed by default.
- **On fail:** not applicable. This check constrains, it does not fail.

### 4.4 `tracking` - set up correctly, or no charge

- **When:** before the line can move to `ready`. Re-checked at air.
- **What is checked:**
  - Promo code exists and resolves on the buyer's site (where testable).
  - Landing URL returns 200 and carries the expected UTM parameters.
  - Attribution pixel is installed and has fired a test event (existing Magellan integration).
  - The code and URL given to the creator match the ones on the line.
- **On fail before air:** line is `blocked`. The agent or buyer gets a requirement to fix. The creator is not asked to record until it clears.
- **On fail at air (aired with wrong code or link):** no charge unless the buyer waives.
- **Note:** a buyer may opt out of pixels. Then only code and URL are checked and the check records `pixel: not_applicable`.

### 4.5 `schedule` - a reschedule still fits

- **Set at booking:** every line has a `run_window` (earliest and latest acceptable air date) and the booking has a flight (start and end).
- **Creator requests a move inside the window:** approved automatically, buyer notified.
- **Move outside the window but inside the flight:** needs approval from the agent (if its mandate allows) or the buyer.
- **Move outside the flight:** treated as a cancellation by the creator.
- **Evidence:** the original date, new date, who approved, and whether exclusivity windows still hold.

### 4.6 `cancellation`

| Who cancels | When | Outcome |
|---|---|---|
| Creator | Any time before air | $0 to buyer. Hold released. Next best match booked if `on_pass: next_best`. Counts against the creator's reliability. |
| Buyer | More than 72h before air | $0. Hold released. |
| Buyer | Inside 72h | Proposed: 50% of the line. Creator may have recorded. |
| No-show | Did not air in the window | Same as creator cancel. |

The 72h and 50% figures are placeholders for a real policy decision.

### 4.7 `read` - talking points read correctly

This is the existing Ad Scorecard / air check, turned into a pass or fail against the brief.

- **Input:** the brief on the line: required talking points, CTA wording, promo code, required disclosures, read type, minimum length, position (pre, mid, post).
- **Method, YouTube:** pull the video, transcribe, locate the ad segment, match against the brief.
- **Method, podcast, baked-in:** pull the episode audio, transcribe, locate the segment.
- **Method, podcast, dynamically inserted:** see section 4.12. The read is checked on the creative asset, and the insertion is confirmed by sampling.
- **Requirements checked:** CTA and promo code said correctly; each required talking point covered; required disclosure present; length at or above minimum; position as booked; fresh read, not a recycled one (audio fingerprint against prior weeks).
- **Result:** pass when all required items are met. Optional items are reported but do not fail the check.
- **On fail:** creator is asked to re-read in a later episode at no cost (proposed: within 14 days and inside the flight). If not possible, no charge.
- **Internal quality grade** (the A to D score) stays internal and feeds the catalog's fit and reliability numbers. The buyer sees met or not met per requirement.

### 4.8 `link` - right link in the show notes

- **Method, podcast:** read the episode's RSS item description and the show's episode page.
- **Method, YouTube:** read the video description through the YouTube API. Check for a pinned comment if the brief requires one.
- **Checked:** exact URL (after redirects) and promo code text. Checked at publish and again at day 7, since notes get edited.
- **On fail:** fix request to the creator with a 24-hour deadline. Status becomes `fixed` with `hours_to_fix` when corrected. Charge is held until fixed. If never fixed: proposed 20% reduction, not a full refund, since the read still aired.

### 4.9 `delivery` - impressions delivered

- **Podcast:** downloads for the episode over 30 days from the connected hosting platform or measurement prefix. IAB-style counting.
- **YouTube:** views on the video at 30 days from the API. For integrated reads, the placement's estimate is already the expected views for a full video.
- **Result:** `ratio = delivered / estimated`.
  - At or above 0.9: pass, charged in full.
  - Under 0.9: fail, triggers `makegood`.
  - Over 1.0: no extra charge.
- **Interim read at day 7** so an agent can react early (shift budget, book a replacement).

### 4.10 `makegood`

Triggered by `delivery` failing. The remedy is chosen at booking, not after:

- `pro_rata` (default): charge `price x ratio`. Simple, no further action.
- `rerun`: a second placement on the same show at no cost, inside the flight. Falls back to pro rata if no slot is open.
- `credit`: the shortfall becomes account credit.

Each make-good is a ledger entry linked to the original line.

### 4.11 `terms` - payment terms

| Term | How it works |
|---|---|
| Pay on verified delivery | Card or bank authorized at booking. Hold placed at accept. Charged when release checks pass. |
| Net 30 | Invoice issued when release checks pass. Needs credit approval. |
| Prepaid balance | Buyer tops up. Holds draw from the balance. Unused holds return. |

Creator payout is separate from buyer payment. Proposed: creator is paid a first portion when `read` and `link` pass (so creators are not waiting 30 days), and the remainder at the 30-day `delivery` check. SpotsNow carries the float and the under-delivery risk on the first portion. This is a real financial decision, see section 9.

### 4.12 Baked-in and dynamically inserted reads

Every podcast placement declares `insertion: baked_in | dynamic`. Both are verified from v1. The checks are the same; the evidence differs.

| Check | Baked-in | Dynamically inserted |
|---|---|---|
| `read` | Transcribe the published episode and match the brief | Creator uploads the recorded read (or SpotsNow pulls it from the ad server). The brief is matched against that asset once. Then the episode is fetched several times from different locations to confirm the asset is actually being inserted |
| `delivery` | Episode downloads at 30 days from connected hosting | Impressions counted per insertion, from the buyer's tracking pixel or VAST tag, cross-checked against the hosting platform's campaign report. Runs against a flight (start and end date) and an impression goal, not one episode |
| `link` | Notes of the one episode | Notes of episodes published inside the flight, if the terms include a show-notes link. Otherwise `not_applicable` |
| `schedule` | One run date inside the run window | A flight. Pacing is checked weekly so a shortfall is visible before the flight ends |
| `makegood` | Pro rata or rerun | The flight is extended until the goal is met, or charged pro rata at flight end |
| `tracking` | Code and URL, pixel optional | Impression pixel or VAST tag is required, since it is the delivery evidence |

Notes:

- Dynamic insertion is easier to count (every insertion fires a pixel) and harder to prove by listening (no single copy of the episode). That is why the read check moves to the asset and the insertion is sampled.
- If a dynamic placement has no impression pixel and no hosting report, it cannot be verified and is listed as `unverified`.
- Pre-recorded host reads inserted dynamically are in scope. Programmatic announcer ads are not.

## 5. The release rule

```
charge(line) =
  0                       if creator passed, cancelled, or no-show
  0                       if tracking failed at air (not waived)
  0                       if read failed and no re-read ran
  0                       if brand_safety post-air failed (default)
  price x min(1, ratio)   otherwise, once link is pass or fixed
```

The platform fee applies to the charged amount, never to the booked amount. Today the fee is 10% charged to the publisher (new brand-show pairs only); the deck plans 15% direct and 7.5% via agency. Which model the endpoint uses is open decision 8.

## 6. API

```
GET  /bookings/:id/checks              all lines, all checks
GET  /bookings/:id/lines/:line/checks  one line
GET  /bookings/:id/result              the receipt: charged, refunded, held
POST /bookings/:id/lines/:line/waive   { check: "tracking", reason }   buyer only
POST /bookings/:id/lines/:line/mark    { correct: false, note }        feeds reliability
POST /bookings/:id/lines/:line/reschedule/approve
```

MCP tools: `checks`, `booking_result`, `mark`.

Webhooks:

```
check.passed            check.failed            check.fixed
check.needs_review      line.blocked            line.rescheduled
line.cancelled          line.replaced           makegood.issued
line.settled            booking.settled
```

Who can do what:

| Action | Agent | Buyer | Creator | SpotsNow ops |
|---|---|---|---|---|
| Read checks and evidence | Yes | Yes | Own lines | Yes |
| Fix tracking requirements | Yes | Yes | | |
| Approve reschedule in flight | If mandate allows | Yes | | |
| Waive a failed check | No | Yes | | |
| Choose make-good remedy | At booking | At booking | | |
| Dispute a check result | Yes (`mark`) | Yes | Yes | Resolves |

## 7. What exists today (from `develop`, read 12/05/2026)

Read from the frontend monorepo and its generated API client. The backend is a separate repo, so backend behavior here is inferred from the contracts.

**Headline: most of the verification engine already exists, on the publisher side (Network OS). The work is to point it at marketplace bookings, expose it to buyers and agents, and connect its verdict to money.**

| Check | Status | What exists | Gap |
|---|---|---|---|
| `credibility` | Partial | Ownership verification only: `/ad-inventory/self-verification` (RSS + OTP, YouTube OAuth), `SpotPodcast.verificationStatus`. Network OS has real data connections (YouTube channel, Megaphone, Art19, Flightpath). | No audience audit on the marketplace. The ToS says metrics are not independently verified. |
| `brand_safety` | Partial | Competitor and category exclusions in campaign generation; listing `visibilitySettings`; Magellan aircheck returns `brand_safety` and `competitive_brands_flagged`; Network OS `BANNED_PHRASE`. | The Magellan flags are returned by the backend but not shown anywhere. No per-show safety screen before a single booking. |
| `price` | Exists | `adInventorySnapshot` (immutable at request time), `pricing {totalPriceInCents, platformFeePercent}`, bundle pricing snapshots, coupons. | The fee is hardcoded at 10% in the UI. |
| `tracking` | Exists | `SpotRequest.details.pixels` (`SPOTSNOW`, `CUSTOM`, `VAST_ID`), promo code, landing URL; `/pixel-checker/brand-pixel-checker` returns `correct`, `added_but_incorrect`, `not_added`, `wrong_place` with fix instructions. | The pixel check is keyed to the Magellan campaign, not the booking. It does not gate going live. |
| `schedule` | Exists | `requestedAdSpots[].requestedWeeks`, `details.runSchedule`, scorecard search windows; Network OS `POST deliveries/{id}/reschedule`. | No result tying the actual air date back to the booked window on the marketplace side. |
| `cancellation` | Exists, no refund | `/cancel`, `/reject` with reasons, deadline auto-cancel, authorization voided if not approved. | No refund or credit endpoint anywhere. |
| `read` | Exists, Network OS only | Compliance requirements (`CTA`, `TALKING_POINT`, `BANNED_PHRASE`, `DISCLAIMER`, `AD_POSITION`, `READ_LENGTH`, `DESCRIPTION_LINK`, `FRESH_READ`) graded against transcripts, each item `MET`, `NOT_MET`, `UNVERIFIABLE`, with evidence. Brand side has the Ad Scorecard (scores, not pass or fail). | The buyer's creatives on the booking (`callToAction`, `dontSay`, talking points) are not turned into requirements. |
| `link` | Partial | `DESCRIPTION_LINK` requirement and episode `descriptionMatch` in Network OS. | Not run for marketplace bookings. No re-check. |
| `delivery` | Exists | Scorecard `delivery {deliveredImpressions, targetImpressions, completionPercent}`; Network OS snapshots and pacing; Magellan `impressions {total, within_capture_window}`. | The payout gate, `spotsChecked`, is a manual admin flag. |
| `makegood` | Exists, Network OS only | `make-good/avails`, `POST make-good`, notices, `makeGoodStatus`. | Nothing on a marketplace booking. Make-goods are contract text only. |
| `terms` | Partial | Card authorized at request, captured on creator approval, paid out after the ad runs via Stripe Connect. Invoice mode, and NET 14 to 90 schedules on campaign proposals. | Release is not tied to check results. No holdback or partial charge. |

Other facts that shape the design:

- **The booking unit is `SpotRequest`** (statuses `DRAFT, PENDING, ACCEPTED, REJECTED, CANCELLED, RUNNING, DELETED`), under `/messaging/spot-requests/*`.
- **A server-side order already exists:** `POST /marketplace-orders` takes an `idempotencyKey` and returns `spotRequestIds`. This is the natural `book` call.
- **Insertion type is already modeled:** `AdType = BAKED_IN | DAI`, with separate include shapes for each.
- **The MCP server is read-only.** `https://backend.spotsnow.io/mcp-pro`, OAuth with scopes, calls metered in credits. No tool books or pays. There are no API keys for brands.
- **Money today:** capture happens when the creator approves, before the ad runs. Refunds for ads that do not run are manual.
- **Fee today:** 10%, charged to the publisher, only when the brand has not advertised on that show in the prior two months.
- **Formats today:** podcast, YouTube, simulcast. "Newsletters" in the code are SpotsNow's own inventory emails, not an ad format.

### Check to source mapping

| Check | Take the result from |
|---|---|
| `read`, `link` | `NetworkOsAdComplianceDto` via `compliance/grade`, with requirements generated from `SpotRequest.details.creatives` |
| `delivery` | `CampaignAdScorecardDto.delivery`, Network OS snapshots, or Magellan impressions for DAI |
| `tracking` | `BrandPixelCheckResponseDto` plus promo code and URL on the booking; `MatchingAdDto.promo_code.found` after air |
| `brand_safety` (post-air) | `MatchingAdDto.brand_safety` and `competitive_brands_flagged` |
| `schedule` | `details.runSchedule` vs scorecard `booking.runDate` and search window |
| `makegood` | Network OS `make-good` endpoints |
| `price` | `adInventorySnapshot` and `pricing` |
| payout gate | Replace manual `TransactionDetailDto.spotsChecked` with the checks verdict |

## 8. Build order

The earlier draft started with new booking and ledger objects. That is no longer needed: `SpotRequest`, `MarketplaceOrder`, `PaymentIntent` and `TransactionDetailDto` are the foundation.

1. **Checks read model on the booking.** One endpoint, `GET /messaging/spot-requests/:id/checks` (and per order), that assembles results from the sources in the mapping above. Read-only, no behavior change. This alone makes verification visible to buyers and agents.
2. **Turn the buyer's creatives into compliance requirements** at accept, and run the existing Network OS grading for every marketplace booking, not just Network OS workspaces. This lights up `read` and `link`.
3. **Automate the payout gate.** Set `spotsChecked` from the checks verdict instead of by hand. Creator payout now follows verification.
4. **Add write tools to the MCP server:** `book` (wraps `POST /marketplace-orders`), `checks`, `booking_result`, behind a new OAuth scope with a spend cap. Add brand API keys for non-MCP agents.
5. **Refund and credit primitive.** Needed for pro rata, no-charge outcomes and cancellations. Today it does not exist.
6. **Pre-air gates:** block `RUNNING` until the pixel checker passes and the brief is approved.
7. **Marketplace make-goods** by reusing the Network OS make-good and reschedule endpoints.
8. **Charge timing.** Decide whether to keep capture at approval (with refunds for failures) or move to capture on verified delivery. See open decision 2.
9. **Surface Magellan `brand_safety`** and add a pre-book safety screen and audience verification.

Steps 1 to 3 need no new money logic and reuse code that is already written.

## 9. Open decisions

1. **Dynamically inserted podcast ads. Decided: both in v1** (section 4.12). Remaining question: which hosting platforms can supply a campaign report or the creative asset by API, and how many sample fetches are enough to call an insertion confirmed.
2. **When to charge, and who carries the float.** Today the card is captured when the creator approves, before the ad runs, and refunds are manual. Moving to charge-on-verified-delivery is cleaner for buyers but changes cash flow. The lower-risk path is to keep capture at approval and add automatic refunds. Separately: Paying creators before the 30-day delivery check means SpotsNow funds the gap and absorbs under-delivery on the early portion. Paying creators at day 30 is safer but may hurt supply.
3. **Podcast measurement access.** Verified downloads need the creator to connect hosting or add a prefix. That is onboarding friction on the supply side. How much unverified inventory is allowed in the catalog, and how is it labeled?
4. **Showing failures to buyers.** The network-facing reports were deliberately positive-only. Here the buyer must see failures because they decide the charge. Confirm that the endpoint shows met or not met per requirement while internal quality grades stay hidden.
5. **Thresholds.** 90% delivery floor, 24h link fix, 14-day re-read, 72h cancellation, 20% link penalty, 0.8 confidence floor. All proposed.
6. **Disputes.** Who rules when a creator says the read was compliant and the check says not? Proposed: SpotsNow ops within 2 business days, evidence visible to both sides.
7. **Fee on make-goods and reruns.** Is the fee charged on a free rerun? Proposed: no.
8. **Fee model.** Keep 10% publisher-side, or move to the deck's 15% direct and 7.5% agency, shown to the buyer as a separate line.
9. **Buyer-side access to Network OS checks.** The grading engine is built for publishers. Decide whether buyers read the same records through the sync bridge or get a mirrored, buyer-safe view.
