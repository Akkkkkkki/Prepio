# Prepio UI/UX Review — 2026-12-10 (recurring routine)

Weekly UX-review routine. Immediate baseline: the 2026-12-03 run (PR #418, not yet
merged). The last merged baseline is
[`2026-11-12`](./2026-11-12-ux-review-routine.md). Operating contract:
[`UX_REVIEW_ROUTINE.md`](./UX_REVIEW_ROUTINE.md).

## Capability check: live browser verified

- **Playwright Chromium: PASS.** Pre-installed; plain `chromium.launch()`.
- **Live app: PASS.** `https://prepio.qiuyue.dev/` returned `200`. The tester login worked
  (`POST auth/v1/token` → `200` → `/interviews`) and writes reached Supabase.
- **Backend logs:** one read-only Supabase `query_logs` call, used to see what the research
  run collected. Nothing was changed in production.

**Coverage:** desktop Chrome 1440×900. Emulated iPhone 13 (portrait, plus 844×390
landscape), Pixel 7 and iPhone SE. Pages and checks:
- Logged-out landing, guest sample, `/auth` (empty submit, wrong password), and a direct
  link to a protected route.
- **One real research run** (Anthropic · Product Manager, with a short fictional CV), plus
  read-only logs for it. Plan review.
- Desktop practice: typed answer, Favorite, Needs work, Save & Continue, Skip, refresh.
- Mobile practice: 4 moves, save, offline save, back online, rotation. Tap reachability on
  three phone sizes.
- Returning user: `/interviews` and `/history`, and the failed run's review page.
- Throttled network (400 ms, 50 KB/s). Keyboard Tab order, computed contrast, and 720 px
  as an approximation of 200% zoom.

**Not covered:** WebKit/Safari (only Chromium is installed here), real devices, screen
readers, CV file upload (out of freeze scope), and the `/profile` flow (404 under the
freeze). The only CV text in any capture is the fictional "LedgerLoop" profile pasted by
this run.

**Side effects on the tester account:** one new research run (completed, 40 questions),
four saved practice answers, two failed flag writes, and several `practice_sessions` rows.

**Product changes since the last run:** none on the frontend. The only product commit on
`main` since #393 is #378 (PREPIO-132, backend JSON-parse fallback). The rest are tests.
We have no evidence that any of it is deployed.

Evidence: [`assets/2026-12-10/`](./assets/2026-12-10/).

## Overall product judgment

**Roughly the same as last week. The research output looks better this week, but the
practice screen has a new trust problem.** The one research run this week was Anthropic ·
Product Manager. It completed in about 60 s with **40 questions (15/15/10)**, against 7–8
last week. The pasted CV visibly shaped the output: the first Technical Round question
was *"Describe a challenging technical problem you solved at LedgerLoop…"*, and the "Your
positioning" panel cites the evaluation-harness work. No backend deploy is recorded, so
this is most likely run-to-run variance, not a fix: 40 → 8 → 40 → 8 → 40 over five weeks.
Practice, the most important surface, is no better. **The first question changes once or
twice just after the answer box appears, and anything already typed is wiped (4 of 4
runs, mobile and desktop).** Flag writes fail for the fifth straight run. On desktop, the
answer box disappears behind a collapsed "Practice tools" drawer from Q2 onward.
**Most important user-facing risk:** a user who starts typing straight away loses their
text, and the question they were reading changes. That breaks "the question is the hero"
and "practice should feel safe" in the first few seconds.

## Top 5 issues

### 1. The first practice question changes after it appears, and typed text is lost
- **Severity:** P1 (data loss in a short window; reproduced 4/4)
- **Area:** practice
- **User scenario:** A user taps **Continue practice** on a card, or opens
  `/practice?searchId=…`, reads Q1 and starts typing.
- **What happened:** The answer box became visible about 3.2–7 s after navigation. Within
  the next 1–2 s the question text changed once or twice. On iPhone 13, for example, it
  went from *"How do you handle ambiguity…"* → *"Give an example of a time when you had to
  balance competing priorities…"* → *"Tell me about a time you failed in an AI project…"*.
  The text typed into the box went back to length 0. Seen in two iPhone 13 runs and two
  desktop runs. In an earlier mobile pass the save button was disabled right after typing
  for the same reason. Each visit also starts a different shuffled set, so refreshing still
  loses your place (repeat).
- **Why it matters:** The user is anxious and in a hurry. The question they started
  answering is replaced, and their words disappear without any message. That is data loss,
  and it also moves the main object on the screen.
- **Recommended fix:** Start the automatic Quick Start (`Practice.tsx:1293-1306`) only
  after questions, flags and saved answers have **all** loaded, and fix the sampled
  question set for the session. Do not re-sample when `setSearchParams` adds `stages=` or
  late data arrives. Keep the textarea read-only, or hide it behind a skeleton, until the
  set is final. Suspected cause, needs confirmation: the auto-start fires on the first
  non-empty `allStages`, then later state changes re-sample the set.
- **Evidence:** probe log in this run (question text and textarea length sampled every
  750 ms after the textarea appeared), iPhone 13 and 1440×900;
  `06-iphone-practice.png` shows the state after the swap.

### 2. Favorite and Needs work still fail on every write
- **Severity:** P1 (repeat, fifth straight live run; release scope;
  [PREPIO-170](https://linear.app/qiuyue/issue/PREPIO-170))
- **Area:** practice
- **User scenario:** A user stars a question and marks another as Needs work.
- **What happened:** Both `POST user_question_flags` calls return **`400` / `42P10`**
  ("no unique or exclusion constraint matching the ON CONFLICT specification"). One toast
  appears: *"Couldn't save your Needs work flag · Try again in a moment."* The Favorite
  failure gets no toast of its own, because the second toast replaces it.
- **Why it matters:** Flags are in the freeze release scope. Without them users can't
  build a review list, and "Try again in a moment" can never succeed.
- **Recommended fix:** Apply `20260710203000_question_flags_per_type.sql` during the
  PREPIO-124 reconciliation. Until then, change the toast so it doesn't suggest retrying,
  and show one toast per failed flag.
- **Evidence:** `05-practice-q2-desktop-drawer-collapsed.png` (toast); console
  `Failed to set flag: {code: 42P10 …}`.

### 3. On desktop the answer box is hidden from Q2 onward, and it is still labelled "Quick notes"
- **Severity:** P1 (the label and false status are a repeat; the hidden drawer is newly
  identified)
- **Area:** practice / copy / accessibility
- **User scenario:** A desktop user saves Q1 and moves to Q2.
- **What happened:** On Q1 the right-hand "Practice tools · Write and save your answer"
  drawer is open. On Q2 it is **collapsed ("Show helpers")**, so there is no answer box on
  screen, and **Save & Continue is disabled**. The user has to work out that "Show
  helpers" holds the answer box. Cause: `PracticeHelperDrawer` is keyed per question with
  `defaultOpen={currentIndex === 0}` (`Practice.tsx:3235-3237`). Unchanged from earlier
  runs: the field is labelled "Quick notes" with placeholder "Capture bullet points…"
  (desktop) or "Jot the beats you want to hit…" (mobile). The textarea has no accessible
  name. **"Saving draft…" appears on an empty box** and later disappears without ever
  confirming "Saved".
- **Why it matters:** Writing the answer is the core action. From Q2 onward desktop hides
  it behind a control labelled as optional help.
- **Recommended fix:** Always render the answer field open, next to the question, on every
  question. Label it "Your answer" with a real `<label>`. Show no status until the user
  types, then "Saved on this device · just now".
- **Evidence:** `04-practice-q1-desktop-cv-question.png` (Q1, drawer open),
  `05-practice-q2-desktop-drawer-collapsed.png` (Q2, drawer closed, Save disabled),
  `06-iphone-practice.png`.

### 4. When research finishes, the dialog doesn't tell the user what to do next
- **Severity:** P2
- **Area:** research / loading
- **User scenario:** A user waits on `/new-interview` while research runs.
- **What happened:** At about 60 s the dialog reached **"Research complete · Done ·
  100%"**. The title still reads **"Research in progress"**, and the footer still says
  **"Safe to leave this screen. Research keeps running…"**. The only next step, **View
  results**, is below the dialog's visible area at 1440×900: the screenshot cuts off at the
  footer. Nothing navigates automatically. The test session sat on this dialog for another
  four minutes without moving on.
- **Why it matters:** This is the moment the user's prep becomes ready. It should go
  straight to "here's your plan", not leave the user unsure whether research is still
  running.
- **Recommended fix:** On `status = completed`, change the title to "Your prep plan is
  ready", hide the "keeps running" footer, and either move **View plan** above the stage
  list or navigate to `/search/:id` automatically after a short beat. The same title and
  footer change fixes the failed state (12-03 #5).
- **Evidence:** `02-research-complete-modal.png`; `ProgressDialog.tsx:148-151`
  (title is fixed), `:249-251` (footer always shown), `:264-272` (buttons come last).

### 5. The plan's Sources list doesn't show the web research the run actually collected
- **Severity:** P2
- **Area:** output / trust
- **User scenario:** A user opens "Why this plan → Sources" to judge whether the plan is
  grounded in research about Anthropic.
- **What happened:** The function logs for this run show company research **found 4
  interview-experience pages and 3 web search results**
  (`HYBRID_RESEARCH_COMPLETE … totalNativeExperiences: 4, totalTavilyDiscoveries: 3`).
  The Sources panel lists only two CV excerpts and one generic "Role norm · AI Product
  Management Trends". The banner says *"Best-guess plan. Limited employer-specific
  evidence was available…"*. The confidence labels also still contradict each other
  (repeat). Phone Screen shows a "medium confidence" badge above a note that begins "Low
  confidence: …", and the stage marked "Start here · highest-leverage round" has only 3
  of the 40 questions.
- **Why it matters:** The product's main claim is "research-driven" prep. If the user sees
  no Anthropic-specific source, the plan reads like generic AI output, even when the
  questions are reasonable. Either the evidence was filtered out (which may be correct,
  given the evidence-integrity work) or it is not being shown.
- **Recommended fix:** Find out why the collected items are not in Sources. If they were
  rejected as untrusted, say so ("We found 7 pages but none were reliable enough to cite").
  If they were accepted, list them. Make each stage's badge and note use one confidence
  value.
- **Evidence:** `03-plan-anthropic-40-questions.png`; edge-function logs at
  2026-12-10 03:12:27–03:13:19Z (search `3856a9f8…`).

### Also observed (P2/P3, not in the top 5)
- **Mobile flag buttons are hidden behind the answer panel** (new, P2). On iPhone 13 with
  a 3-line question, and on iPhone SE with every question, Favorite and Needs work sit
  under the fixed answer panel. A tap at their centre lands on the panel. They become
  reachable only if the user scrolls. On Pixel 7 they were reachable without scrolling.
  `07-iphonese-flags-covered.png`.
- **Refresh mid-practice still returns to the setup screen** and reshuffles the questions
  (repeat, P2).
- **The plan page still flashes "Building Your Prep Plan · Research complete! · 100%"**
  after the finished plan has already rendered (repeat, P2). `12-plan-building-flash.png`.
- **Phone landscape still uses the desktop layout.** At 844×390 the question is off-screen
  below the progress card, and Save & Continue is at y≈751 (repeat, P2).
  `09-iphone-landscape.png`.
- **The research-failure page is unchanged:** "Error Loading Interview Research · Search
  processing failed. Please try again." (repeat, P2). `10-research-error-page.png`.
- **Every mobile plan stage shows "TBD" metadata:** 8 occurrences on the iPhone plan view
  (repeat, P3).
- **The realtime console error is still present:** `cannot add postgres_changes callbacks
  … after subscribe()` (repeat, P3).
- **Contrast:** 12 px helper text on `/new-interview` is still **4.06:1** and the 18 px
  subtitle is 4.42:1 (repeat). The company field still has no `aria-invalid` or
  `aria-describedby`. `/new-interview` and the plan have no `<main>` landmark; the skip
  link targets a `div`.
- **The landing sample is still collapsed** while the copy says "Explore a fixed example
  below" (repeat, P3).
- **Unthrottled, `/interviews` cards took about 4.5 s** to appear on desktop. Skeletons
  cover the wait. With a throttled network: skeletons at about 5.6 s, cards at about
  10.2 s. `11-slow-network-skeleton.png`.
- **Working well:**
  - The guest sample makes zero network requests.
  - A direct link to `/history` redirects to `/auth`.
  - "Invalid login credentials" is shown inline.
  - The research CTA updates as you type ("Research Anthropic →").
  - Research progress moves steadily (5% → 10% → 40% → 75% → 100% in 60 s).
  - The CV is used visibly in questions and positioning.
  - The offline banner is honest ("research, auth, and practice saves stay disabled until
    you reconnect"), and Save is disabled while offline. The draft survived, and saving
    worked once back online.
  - Saved answers show on the card ("4 of 40 answered · 10%").
  - Empty History copy explains where unfinished answers live.
  - No horizontal scroll on Pixel 7 or iPhone 13, or at 720 px.
  - Focus rings are visible in Tab order.
  - Mobile controls are at least 44 px.

## Journey scorecard

| Area | Score | Δ vs 12-03 | Notes |
|---|---:|:---:|---|
| First-time understanding | 4 | = | Honest fictional sample with zero network calls; still collapsed behind a click. |
| Research entry | 4 | = | Company-only start, dynamic CTA, disabled until valid, clear CV privacy copy. |
| Research progress/loading | 3 | = | Steady, honest progress (~60 s). The finished state still says "in progress" and hides View results. |
| Generated output clarity | 3 | ▲ | 40 questions with visible CV tailoring; Sources show no employer evidence; confidence labels contradict each other. |
| Practice mode | 2 | = | New: question swap that wipes typed text, and a hidden desktop answer box on Q2+. Flags still broken. |
| Mobile usability | 3 | = | Portrait is solid with 48 px controls and an honest offline state; flags hidden behind the answer panel on smaller phones; landscape broken. |
| Resume/profile trust | 4 | ▲ | Pasted CV visibly used (LedgerLoop question, positioning, CV sources); privacy copy clear. Profile is out of scope. |
| Dashboard/history/resume | 4 | = | Resume cards with dates and accurate counts; skeletons; honest empty History. |
| Error/empty states | 2 | = | Offline and empty states excellent; research failure is generic; flag failure suggests a retry that can't work. |
| Accessibility | 3 | = | Focus rings visible; unlabelled answer textarea; 4.06:1 helper text; no `<main>`. |
| Copy quality | 3 | = | Mostly direct. Problems: "Quick notes" for the answer, "Saving draft…" on an empty box, "in progress" on a finished run. |

## Regression check

- **New: the first practice question changes after it loads, and typed text is lost**
  (#1). It may have existed before. Earlier runs typed after longer waits and wouldn't have
  seen it. The frontend is unchanged since #393, so this is not caused by a new merge.
- **Newly identified (not a regression): the desktop answer drawer collapses on Q2+** (#3),
  and **the completion dialog hides View results** (#4). Both are visible in the unchanged
  code.
- **Better: question depth.** This run produced 40 questions, against 7–8 last week. No
  deploy is recorded, so treat this as variance until PREPIO-124 lands.
- **Unchanged and still broken:**
  - Flag writes (PREPIO-170).
  - "Quick notes" label and the false "Saving draft…".
  - Refresh loses the session.
  - The plan's "Building" flash.
  - Landscape layout.
  - The research-failure page.
  - 4.06:1 helper text.
  - The collapsed landing sample.
  - The realtime subscription error.
- **No frontend regressions caused by new merges.**

## Recommended tickets (ready to file, not auto-filed this run)

Not filed automatically: this is an unattended run, and the freeze asks a human to triage
new work. PREPIO-124 and PREPIO-170 already cover the deploy and the flags. Tickets from
the 11-26 and 12-03 runs that are still open are not repeated here.

1. **[Bug · area:practice] Freeze the practice question set before showing the answer box.**
   Run the automatic Quick Start only after stages, questions, flags and saved answers have
   loaded. Do not re-sample after the `stages=` URL rewrite. Add a test that types within
   500 ms of the textarea mounting. *Acceptance:* Q1 never changes after it has rendered,
   and typed text survives start-up.
2. **[Bug · area:practice] Keep the desktop answer field visible on every question.**
   Remove `defaultOpen={currentIndex === 0}` from the practice-tools drawer
   (`Practice.tsx:3237`), or move the answer field out of the drawer. *Acceptance:* on Q2+
   the answer box is visible without clicking "Show helpers".
3. **[Improvement · area:practice] Label the answer field and make its status honest.**
   "Your answer" with a real `<label>`. No status on an empty box. "Saved on this device ·
   just now" once a draft is stored. *Acceptance:* the axe "textarea has accessible name"
   check passes, and no "Saving draft…" text appears on an empty field.
4. **[Improvement · area:research-pipeline] Make the completed research dialog lead to the
   plan.** On `completed`: title "Your prep plan is ready", hide the "keeps running"
   footer, put **View plan** above the step list (or auto-navigate). *Acceptance:* at
   1440×900 and 390×844 the primary CTA is visible without scrolling when research
   completes.
5. **[Bug · area:practice] Keep mobile Favorite and Needs work above the answer panel.**
   Move the flag buttons into the fixed action row, or add enough bottom padding to the
   question card that they are never under the panel. *Acceptance:* on iPhone SE
   (375×667), a tap at each flag's centre hits the button for a 4-line question.
6. **[Chore · area:research-pipeline] Explain the gap between collected evidence and the
   Sources panel.** For search `3856a9f8…`, find why 4 native and 3 Tavily items are not in
   Sources. Either list them, or say how many were found and rejected. *Acceptance:* the
   Sources panel's count of employer evidence matches what the run collected, or the panel
   explains the difference.

---

Capability: live browser verified
