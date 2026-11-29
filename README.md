# CampusFest Growth Center: RISA Growth APM Assignment

**Author:** Prateesh Dahiya  
**Challenge:** A, Attendee Growth  
**City:** Delhi  
**Deliverables:** (1) 3-slide strategy PDF, (2) Growth Center web app (`index.html` + `api/gemini.js`), (3) this README.

Fact vs assumption: **[F]** = taken from the provided 2025 dataset; **[A]** = my assumption, to be validated.

---

## 1. Why Challenge A and why Delhi

- Challenge A's dataset has the full funnel (campaigns, daily spend, identified people, registrations, status history, check-ins), so every conversion rate in my model is measured, not guessed. [F]
- The Sponsor dataset reports confirmed partnership values, but its own Read me says these are "not proof of bank receipt", so "cash collected" could not be measured from it.
- Delhi **[A]**: Tier-1, very large student population and metro-connected campuses, so college-club and referral channels (the cheapest in the data) can scale. I did **not** source a Delhi student-population figure; the model scales from 2025 channel pools instead of a top-down market size. If asked, this is the weakest part of the city justification.

## 2. Data sources and cleaning rules [F]

Source: `Attendee_Dataset.xlsx` (CampusFest 2025, synthetic, 15 Jan to 20 Apr 2025). Rules applied, following the file's own Read me:

| Rule | Effect |
|---|---|
| Deduplicate by stable ID (activity, history, event IDs) | 2 duplicate daily-marketing rows, 4 registration-history rows, 20 check-in rows removed |
| External people only (`person_type = external`) | Drops 40 internal, 10 staff, 10 test records |
| Registration status = latest history version per `registration_id` | 2,500 confirmed, 183 cancelled, 88 waitlisted, 29 interested |
| Attendance = `result = admitted` AND `verification = verified`, unique `person_id` | Pending/unverified/denied excluded; repeat admissions count once |
| Attribution = recorded first-source campaign (`first_campaign_id`, registration `campaign_id`) | Association only, not incrementality |
| Reach | Anonymous session counts; **not** unique people, so excluded from the funnel |

## 3. 2025 baseline results [F]

| Campaign | Spend Rs | Identified | Registered | Confirmed | Attended | Rs/attendee | Show-up |
|---|---|---|---|---|---|---|---|
| Campus Ambassadors | 42,000 | 600 | 520 | 480 | 390 | 108 | 81% |
| Paid Social | 93,000 | 960 | 680 | 580 | 340 | 274 | 59% |
| Creator Partners | 59,000 | 490 | 350 | 290 | 175 | 337 | 60% |
| College Partnerships | 31,000 | 500 | 450 | 420 | 385 | 81 | 92% |
| Student Referrals | 19,000 | 410 | 350 | 320 | 275 | 69 | 86% |
| Organic Search | 14,000 | 290 | 250 | 225 | 195 | 72 | 87% |
| Community Groups | 16,000 | 250 | 200 | 185 | 165 | 97 | 89% |
| **Total** | **274,000** | **3,500** | **2,800** | **2,500** | **1,925** | **142 blended** | **77%** |

Plus 125 walk-ins (verified admitted external people with no registration) = **2,050 unique external visitors**. Revised-plan goals (15 Mar 2025): 3,600 identified, 3,200 registrations, 2,200 unique visitors, Rs 300,000 budget. Actuals: 97% / 87.5% / 93% / 91% of budget used.

Show-up = attended / confirmed. Cost per attendee = spend / campaign-attributed attendees (walk-ins are unattributed and excluded from this cost).

## 4. The model (Slide 1) [A on parameters]

For each campaign *i*, with 2025 spend `s0`, confirmed `c0`, attended `a0`:

```
ratio_i      = (spend_2026_i / s0_i) ^ beta               # diminishing returns, beta = 0.7 [A]
confirmed_i  = c0_i * ratio_i
show_up_i    = min(0.95, (a0_i / c0_i) * (1 + lift))      # lift: Base 6%, Stretch 15% relative [A]
attended_i   = confirmed_i * show_up_i
identified_i = ident0_i * ratio_i ;  registered_i = reg0_i * ratio_i
visitors     = sum(attended_i) + 125 walk-ins
```

Check: with 2025 spend and lift 0 the model returns exactly 2,050.

| Scenario | Channel spend | Reserve | Budget | Lift | Visitors |
|---|---|---|---|---|---|
| Base | 55k / 60k / 30k / 50k / 35k / 25k / 25k = 280k | 20k | 300k | 6% | **2,559** (+25%) |
| Stretch | 65k / 55k / 25k / 65k / 50k / 35k / 30k = 325k | 35k | 360k | 15% | **3,062** (+49%) |

Channel order: Ambassadors, Paid Social, Creators, College, Referrals, Organic, Community. Stretch is 139% of the 2,200 goal.

**Capacity [A]:** the venue cap of 2,000 per day is not in the data. In 2025 day 1 had 1,470 unique verified visitors, 71.7% of the 2,050 total. Stretch implies a day-1 peak of 3,062 x 0.717 = about 2,196, which exceeds the assumed cap; hence idea 5.

## 5. Prioritization framework (Slide 2)

ICE = average of Impact, Confidence, Ease (each 1 to 10), then ties broken by incremental visitors.

| Rank | Idea | I/C/E | ICE | Incremental visitors (lever alone) |
|---|---|---|---|---|
| 1 | Show-up engine (reminders, slot choice) | 9/8/9 | 8.7 | +208 |
| 2 | College + ambassador pods | 8/8/6 | 7.3 | +401 |
| 3 | Referral loop | 8/7/7 | 7.3 | +266 |
| 4 | Organic + community | 6/7/7 | 6.7 | +267 |
| 5 | Capacity + walk-in desk | 7/8/5 | 6.7 | protects about 200, not added |

Gross of ideas 1 to 4 = +1,142; cutting Paid Social (93k to 55k) and Creators (59k to 25k) = -184; interaction effect = +54 (a plug: show-up lift applies to a larger base). Net = +1,012 = Stretch 3,062 minus 2,050. ICE scores are my judgment, not measured.

## 6. Thresholds (Slide 3)

Channel rule, used identically in the app flags and on the slide, with 2025 blended cost Rs 142:
SCALE if cost < 0.85x blended and show-up >= 80%; CHANGE if show-up < 70% or cost > 1.15x; STOP if cost > 1.5x. Idea-specific signals (invites per registrant 0.4, slot fill, reminder gaps) are my assumptions to be tuned after weeks 1 and 2.

## 7. The product

Static web app: `index.html` (plain HTML/JS, no build step) plus one serverless function `api/gemini.js`.

- **Overview:** KPIs vs revised targets, funnel, automatic diagnosis.
- **Campaigns:** every spend/funnel number is editable; cost per attendee, show-up, conversion and the SCALE/CHANGE/STOP flag recompute immediately. "+ Task" turns a flag into a task. "Reset to 2025 original" restores the source data.
- **Plan 2026:** budget, lift, beta, venue cap and per-campaign spend are editable; projected funnel, visitors and day-1 peak recompute. Presets: 2025 as-is, Base, Stretch.
- **Tasks:** add, change status, delete; owner, due date, campaign link. Seed task due dates are relative to the day the app is opened.
- **AI Growth Analyst:** two modes. (1) With the Gemini proxy configured, an LLM receives the **current** dashboard state (including any edits) on every question, with instructions to use only that data, show arithmetic, separate evidence from assumptions, and say when data cannot answer. (2) Without it, a built-in rule-based engine answers from the same live state (stop/scale, funnel leak, a named campaign, Base vs Stretch, task creation) and refuses questions the data cannot support (college-level results, demographics, revenue, causal lift). In both modes tasks are only **proposed**; they are saved after the user presses Confirm.
- **Persistence:** changes are saved in the browser's localStorage (per browser, not shared between users). The original 2025 data stays embedded in the page for testing.

Suggested workflow demo: ask "Which campaign should we stop and why?", then "Create a task to fix it" (follow-up), confirm the task and check Tasks; edit Paid Social's attended number in Campaigns and ask again (changed data); then ask "Which college had the highest turnout?" (should refuse: no institution data).

## 8. Setup and deployment

Local: open `index.html` in a browser. The rule-based analyst works with no setup.

Hosted with the LLM (Vercel):
1. Create a Gemini API key at aistudio.google.com (free tier; keep billing off).
2. Put `index.html` and `api/gemini.js` in a GitHub repo (keep the `api` folder name).
3. In Vercel, import the repo and add environment variable `GEMINI_API_KEY` (optional `GEMINI_MODEL`; check AI Studio for current model names; default is gemini-2.5-flash). Deploy, or Redeploy after changing variables.
4. Open the `.vercel.app` URL: on that host the app uses `/api/gemini` automatically and the header badge reads "Gemini Live + Data Engine". If the call fails, the answer says so and falls back to the rule-based engine.

The key lives only in Vercel's environment variables, never in the repo. The function sends no CORS headers (same-origin use only) and limits request size. Delete the key after review.

## 9. Tools used

AI assistance (Claude) for analysis, code and slide generation; Python with pandas for cleaning and aggregation; reportlab for the PDF; Vercel for hosting; Google Gemini API for the optional LLM mode. I should be able to explain every number; figures marked [A] are my assumptions.

## 10. Known limitations

- The UI has had limited end-to-end testing; the analyst logic was tested on sample questions in Node, not by a full browser test or against the live Gemini API.
- Without the Gemini proxy, the analyst is keyword-rule based: it reads live data but may give a generic summary for unusual questions.
- Data is stored per browser (localStorage), not in a shared database, so collaborators do not see each other's edits.
- No "as-of date" snapshot selector, so no historical replay of targets by date.
- Attribution is first-source association, not causal; no demographics, college-level, revenue or ticket data exists, so those questions cannot be answered.
- Beta, lift, venue cap, Delhi justification and ICE scores are assumptions; the Delhi market size is not sourced.
- Channel flags use the 2025 blended cost as the benchmark; a different mix would need re-calibration.
