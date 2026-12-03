# Prepio UI/UX Review — 2026-12-03 (recurring routine)

Weekly UX-review routine. Immediate baseline: the 2026-11-26 run (PR #414, not yet
merged). The last merged baseline is
[`2026-11-12`](./2026-11-12-ux-review-routine.md). Operating contract:
[`UX_REVIEW_ROUTINE.md`](./UX_REVIEW_ROUTINE.md).

## Capability check: live browser verified

- **Playwright Chromium: PASS.** Pre-installed; plain `chromium.launch()`.
- **Live app: PASS.** `https://prepio.qiuyue.dev/` returned `200`. The tester login worked
  and writes reached Supabase.
- **Backend logs:** read-only edge-function logs (Supabase `query_logs`) were used to find
  the root cause of the failed research run. Nothing was changed in production.

**Coverage:** desktop Chrome 1440×900; iPhone 13 (portrait, plus 844×390 landscape) and
Pixel 7 emulation; logged-out landing, guest sample, `/auth` (empty submit, wrong
password); direct links to protected routes (including the return to `/history` after
login); **two real research runs**: OpenAI · Solutions Architect with a short fictional
CV, and Stripe · Data Product Manager; plan review; desktop practice (typed answer,
Favorite, Needs work, Save & Continue, Skip, refresh); mobile practice (5 questions,
offline save, back online, rotation); `/interviews` and `/history` as a returning user;
throttled network (400 ms, 50 KB/s); keyboard Tab order; computed contrast; 720×450 as an
approximation of 200% zoom.

**Not covered:** WebKit/Safari (only Chromium is installed here), real devices, screen
readers, CV file upload (out of freeze scope). The only CV text in any capture is the
fictional QA profile pasted by this run.

**Side effects on the tester account:** two new research runs (one failed, one completed),
one saved practice answer, and several `practice_sessions` rows.

**Product changes since the last run:** none on `main`. The last product commit is #393
(2026-11-15, interview-card start dates). Everything that changed in behaviour this week
came from the backend.

Evidence: [`assets/2026-12-03/`](./assets/2026-12-03/).

## Overall product judgment

The product is **worse this week, and the cause is in the backend, not the UI.** One of
two fresh research runs (OpenAI · Solutions Architect) **failed outright**. The model
returned a question with no text. The function's bulk insert hit a `NOT NULL`
violation, and the whole run was thrown away after four stages had already been saved.
The run that worked (Stripe · Data Product Manager) produced **8 questions, of which 7 are
visible**. Two weeks ago runs produced 40. `main` already *detects* both failures
(`QUESTION_MINIMUMS` 15/15/10 and a non-empty `question` check in
`prep-plan-validation.ts`) and runs one repair pass. The production logs show neither,
which strongly suggests the deployed `interview-research` predates the August validation
work (PREPIO-79), as `FREEZE_RELEASE.md` warns. Deploying `main` alone would not *enforce*
either rule, though. When repair fails, `synthesizePrepPlan` (`index.ts:872-915`) marks
the plan `synthesisQuality.degraded` and still returns it for persistence. A plan below the
minimum can still complete, and a blank question that survives repair still reaches the
unguarded insert. The frontend is unchanged. What worked before still works:
research entry, offline handling, the resume cards and the slow-network skeletons. Every
practice defect from last week is still there.
**Most important user-facing risk:** a user who waits through research gets either "Research
failed: Unknown error" or a 7-question plan that claims "~25 min end-to-end". This breaks
the "depth over breadth" promise at the very first output. The fix that matters is
deploying the reviewed backend (PREPIO-124), not more UI work.

## Top 5 issues

### 1. One malformed generated question aborts the whole research run
- **Severity:** P0 (core research broken for this input; 1 of 2 runs this cycle)
- **Area:** research
- **User scenario:** A signed-in user enters OpenAI · Solutions Architect, pastes their CV
  and waits.
- **What happened:** At about 45 s, progress went from 40% to **0%** and the modal showed
  **"Research failed: Unknown error · Needs attention"**. The toast said "The research
  process encountered an error. Please try again." The function logs show the cause:
  - `PrepPlan synthesis complete … Questions: 10 (core: 4, follow-up: 3, depth: 3)`
  - `✅ PrepPlan saved` → `✅ 4 stages saved` → `Saving interview questions...`
  - `❌ DB operation failed (Insert interview questions): code 23502 … null value in column
    "question" of relation "interview_questions"`. The failing row has
    `stage_id = null, question = null`.
  - `Progress updated: Research failed (0%)`

  The persistence loop (`supabase/functions/interview-research/index.ts:1016-1047`) passes
  `q.question` straight into one batch insert, so one bad item fails all ten. The plan and
  stages have already been written, so the run leaves partial data behind and is marked
  failed. The same company and role also failed on 2026-10-27; its card still says
  "Research needs attention".
- **Why it matters:** Research is the product's wedge. This is the worst result for
  an anxious user: they waited, gave their CV, and got "Unknown error".
- **Recommended fix:** (a) **Required:** add a guard at the persistence boundary that
  drops or repairs items with a blank `question` before the insert, so one bad item can never
  fail the run. Deploying alone is not enough: on `main`, `validatePrepPlan` flags an empty
  `question` (`prep-plan-validation.ts:133`) and attempts one repair, but if the repair is
  rejected the original plan, still containing the blank question, is persisted
  (`index.ts:872-915`). (b) Deploy the reviewed freeze backend (PREPIO-124) so that
  validation and repair run at all. (c) Record the real failure step ("Saving questions") rather than resetting
  to "Collecting sources · Current".
- **Evidence:** `assets/2026-12-03/03-research-failed-modal.png`; edge-function logs
  2026-12-03 03:12:28–03:13:05Z (search `c08aa1d4…`).

### 2. Fresh plans are shallow (7–8 questions), and the copy around them is not honest
- **Severity:** P1
- **Area:** output / practice / copy
- **User scenario:** A user finishes research for Stripe · Data Product Manager and opens
  the plan.
- **What happened:** The plan says **"You're set up with 7 questions across 4 stages … ~25
  min end-to-end"**: 2 + 2 + 2 + 1 questions, mostly generic ("What is your approach to
  integrating AI solutions into existing product lines?"). The logs show `Questions: 8
  (core: 3, follow-up: 3, depth: 2)` and `8 questions saved`. One question is stageless and
  hidden (PREPIO-195), so the card says "1 of **8** answered" while the plan says **7**.
  The **mobile** practice setup then says **"10 questions · 15 to 20 min"** and "Jump in
  with 10 shuffled questions". Only 7 exist, and desktop correctly says "7 … 11 to 14 min".
  Recent question counts per run: 40 (11-12), 8 (11-19), 40 (11-26), 10 (12-03, failed),
  8 (12-03).
- **Why it matters:** The product principle is 30–50 tailored questions. Seven mostly
  generic questions look like a ChatGPT answer, and the timing and count copy overstate
  what the user is getting.
- **Recommended fix:** The deployed pipeline is not running validation or the repair pass
  at all. On `main` this run would have logged a structured validation line and "(after
  repair)"; the production log shows neither. Deploying `main` makes a repair attempt
  likely to raise the count. It does not guarantee 40: a plan still short after repair is
  persisted with `synthesisQuality.degraded = true`. The plan page should therefore show
  that degraded marker honestly (for example, "Fewer questions than usual; we couldn't find
  enough evidence"). In the frontend, make the mobile setup summary use the real count
  (`min(10, available)`), as desktop already does.
- **Evidence:** `05-plan-stripe-7-questions.png`, `08-iphone-setup-10-questions.png`,
  `02-interviews-desktop.png`; logs at 2026-12-03 03:15:17Z.

### 3. Favorite and Needs work still fail on every write
- **Severity:** P1 (repeat, fourth straight live run; release scope;
  [PREPIO-170](https://linear.app/qiuyue/issue/PREPIO-170))
- **Area:** practice
- **User scenario:** A user marks a question Needs work so they can come back to it.
- **What happened:** Both writes return `400` / `42P10` ("no unique or exclusion constraint
  matching the ON CONFLICT specification"). One toast appears: "Couldn't save your Needs
  work flag · Try again in a moment". (In the capture the Needs-work control looks
  highlighted after the failure. The code shows this is not stuck state: `handleToggleFlag`
  in `Practice.tsx:1379-1425` updates `questionFlags` only after a successful write, and the
  pressed state comes from `questionFlags`. The highlight is most likely focus or hover
  styling on the button that was just clicked.)
- **Why it matters:** Flags are part of the freeze release scope, and users cannot build a
  review list.
- **Recommended fix:** Apply `20260710203000_question_flags_per_type.sql` as part of the
  PREPIO-124 reconciliation. Until then, drop the "Try again in a moment" suggestion,
  because retrying cannot work while the constraint is missing.
- **Evidence:** `07-practice-desktop-flags.png`; console `Failed to set flag: {code:
  42P10 …}`.

### 4. The answer box is still labelled "Quick notes" and shows a false save status
- **Severity:** P1 (repeat of 11-12 #1 and 11-26 #3; unchanged)
- **Area:** practice / copy / accessibility
- **User scenario:** A user opens Q1 on their phone and looks for where to answer.
- **What happened:** Mobile shows "Quick notes · Saved on this device while you practice",
  the placeholder "Jot the beats you want to hit…", and **"Saving draft…" on an empty
  box**. On desktop, "Start answering" leaves focus on `BODY`. The textarea has no
  accessible name on either layout (no `<label>`, `aria-label` or `aria-labelledby`).
- **Why it matters:** The current question is the hero, and the user's answer to it is the
  core action. Labelling it as scratch, with a save status that isn't true, undercuts both.
- **Recommended fix:** As in the earlier tickets: "Your answer" with a real `<label>`; no
  status until the user types; focus the field on "Start answering".
- **Evidence:** `09-iphone-practice.png`, `07-practice-desktop-flags.png`.

### 5. The research-failure state misreports what happened and offers no real recovery
- **Severity:** P2
- **Area:** research / error states / copy
- **User scenario:** The user from #1 reads the failure modal, then reopens the run from
  Your interviews.
- **What happened:** The modal title still says **"Research in progress"**. The step list
  marks **"Collecting sources · Current"**, although it failed while saving questions.
  Progress shows 0%, and the footer still says **"Safe to leave this screen. Research keeps
  running…"**. The card's "Review research" link opens a page titled **"Error Loading
  Interview Research · Search processing failed. Please try again."** It does not name the
  run, give a reason, or say whether the company, role and CV are kept.
- **Why it matters:** Users need to know what happened, what to do next, and whether their
  work is safe. This state fails all three, and it contradicts itself.
- **Recommended fix:** On `status = failed`: change the title to "Research didn't finish",
  hide the "keeps running" footer, freeze the step list where it stopped, and give one
  sentence a user can understand ("We couldn't finish the question set for OpenAI ·
  Solutions Architect. Your inputs are saved."). Add a primary "Retry with the same
  details" action.
- **Evidence:** `03-research-failed-modal.png`, `04-research-error-page.png`.

### Also observed (P2/P3, not in the top 5)
- **Refresh mid-practice still returns to setup** (repeat, P2). Quick Start then
  reshuffles the questions, so the user loses their place.
- **The plan page still flashes "Building Your Prep Plan · Research complete! · 100%"** for
  about 0.5–1 s, between 2.6 s and 3.1 s after load, on a completed plan (repeat, P2).
  `06-plan-building-flash.png`.
- **Phone landscape still uses the desktop practice layout**: Save & Continue is at
  y≈779 in a 390 px viewport (repeat, P2). `11-iphone-landscape.png`.
- **Confidence labels contradict each other** on the Anthropic plan: the stage badge says
  "medium confidence" while its note starts "Low confidence: …" (new, P3).
- **Every mobile plan stage reads "Duration TBD · Interviewer TBD"**, which looks like an
  unfinished template (new, P3).
- **ETA still jumps:** "~22s remaining" at 10%, then "~30s", then "~34s" at 40% (repeat,
  P3). The realtime console error (`cannot add postgres_changes callbacks … after
  subscribe()`) is still present (repeat, P3).
- **Contrast:** 12 px helper text on `/new-interview` is still **4.06:1**; the 18 px
  subtitle is 4.42:1 (repeat). The plan page still has no `<main>`; `/auth` has neither a
  `<main>` nor a page-specific `<h1>` ("Prepio"). The company field has no
  `aria-invalid`/`aria-describedby` and gives no message when Enter is pressed with it
  empty (the submit button is disabled instead). The terms/privacy line on `/auth` still
  has no links.
- **Landing sample is still collapsed** while the copy says "Explore a fixed example
  below" (repeat, P3).
- **Working well:** the guest sample makes zero network requests; the post-login redirect
  returns to the deep-linked route (`/history`); the offline banner is honest and Save &
  Continue is disabled offline ("Draft kept in this tab"); `/interviews` shows skeleton
  cards on a throttled network; there is no horizontal scroll on Pixel 7 or at 720 px; Tab
  focus rings are visible; the "What the answered count means" tooltip on cards is reachable
  by keyboard; mobile touch targets are ≥44 px apart from the off-screen skip link.

## Journey scorecard

| Area | Score | Δ vs 11-26 | Notes |
|---|---:|:---:|---|
| First-time understanding | 4 | = | Honest fictional sample, zero network calls; still collapsed behind a click. |
| Research entry | 4 | = | Company-only start, dynamic "Research OpenAI →" CTA, disabled until valid, clear CV privacy copy. |
| Research progress/loading | 3 | ▼ | Happy path is still good (~40 s). The failure path says "in progress" and "keeps running" after it has failed. |
| Generated output clarity | 2 | ▼ | 7 visible questions in a plan that claims ~25 min; card says 8; mobile setup says 10. |
| Practice mode | 2 | = | Question is the hero; flags broken, answer box mislabelled, refresh loses the session. |
| Mobile usability | 3 | = | Portrait good (48 px controls, honest offline state); landscape still uses the desktop layout; wrong count on setup. |
| Resume/profile trust | 3 | = | Clear privacy copy; CV accepted, but a CV-backed run failed with "Unknown error". |
| Dashboard/history/resume | 4 | = | Resume cards, start dates, return after deep link and skeletons all good; counts include hidden questions. |
| Error/empty states | 2 | ▼ | Offline and empty History are excellent; research failure is generic and contradicts itself. |
| Accessibility | 3 | = | Focus rings visible; unlabelled answer textarea; 4.06:1 helper text; missing `<main>` landmarks. |
| Copy quality | 3 | = | Mostly direct; "Quick notes" vs answer, "Saving draft…" on an empty box, "Unknown error". |

## Regression check

- **New: a research run failed end to end** (OpenAI · Solutions Architect, with CV).
  Cause: an empty generated question breaks the batch insert (#1).
- **Worse: question depth.** Fresh runs produced 8 and 10 questions, against 40 on 11-12
  and 11-26. The run-to-run variance and the missing validation log both point to the
  deployed function, not to any frontend change.
- **New copy defect:** mobile practice setup hard-codes "10 questions · 15 to 20 min". It
  only shows now because plans have fewer than 10 questions.
- **Unchanged and still broken:** flag writes (PREPIO-170); "Quick notes" answer label and
  false "Saving draft…"; refresh loses the session; plan "Building" flash; landscape
  layout; 4.06:1 helper text; collapsed landing sample; ETA jitter; realtime subscription
  error.
- **No frontend regressions.** Nothing has merged to `main` since #393.

## Recommended tickets (ready to file, not auto-filed this run)

Not filed automatically: this is an unattended run, and the freeze asks a human to triage
new work. PREPIO-124, PREPIO-170 and PREPIO-195 already cover the deploy, the flags and
the stageless questions. Tickets from 11-26 that are still open are not repeated here.

1. **[Bug · area:research-pipeline] Never let one malformed question fail a research run.**
   In `interview-research/index.ts` (around `addQuestions`, lines 1016–1047), skip or
   repair items whose `question` is blank before the batch insert, and log how many were
   dropped. Add a unit test with a `{question: null}` item. *Acceptance:* a plan with one
   blank question completes with N−1 questions, not `23502`.
2. **[Chore · area:infra] After the freeze deploy, confirm the deployed `interview-research`
   runs validation and the repair pass.** Attach production log evidence of a
   `validation`/`repair_attempted` line to PREPIO-124. *Acceptance:* a fresh run logs its
   validation outcome, and any plan below `QUESTION_MINIMUMS` is persisted with
   `synthesisQuality.degraded = true`. Validation is detection plus repair, not a
   persistence gate, so do not expect "≥ 40 or fail".
3. **[Bug · area:practice] Mobile practice setup shows the real question count and time.**
   Replace the hard-coded "10 questions · 15 to 20 min" and "Jump in with 10 shuffled
   questions" with the computed count and range used on desktop. *Acceptance:* a 7-question
   plan shows "7 questions · 11 to 14 min" on both layouts.
4. **[Improvement · area:research-pipeline] Make the failed-research modal honest.** When
   `status = failed`: change the title to "Research didn't finish", hide "Safe to leave…
   keeps running", keep the step where it failed instead of resetting to step 1 at 0%, and
   add "Retry with the same details". *Acceptance:* no "in progress" wording appears on a
   failed run.
5. **[Improvement · area:research-pipeline] Rewrite the research-failure review page.**
   Replace "Error Loading Interview Research / Search processing failed" with copy that
   names the company and role and says inputs are kept. Make the primary action re-run
   with the same inputs.
6. **[Improvement · area:practice] Make the plan's confidence labels and stage metadata
   agree.** A stage badge and its note must not show different confidence levels. Hide
   "Duration TBD · Interviewer TBD" when both are unknown, rather than showing template
   text.

---

Capability: live browser verified
