# Prepio UI/UX Review — 2026-12-24 (recurring routine)

Weekly UX-review routine. Immediate baseline: the 2026-12-17 run (PR #423, not yet
merged). The last merged baseline is
[`2026-11-12`](./2026-11-12-ux-review-routine.md). Operating contract:
[`UX_REVIEW_ROUTINE.md`](./UX_REVIEW_ROUTINE.md).

## Capability check: live browser verified (guest only) + local signed-in build

- **Playwright Chromium: PASS.** Pre-installed; plain `chromium.launch()`.
- **Live app: PASS.** `https://prepio.qiuyue.dev/` returned `200` in 0.54 s.
- **The live backend could not be reached from this sandbox.** The agent proxy refused the
  CONNECT to the production Supabase host (`502`). On `/auth`, a wrong-password attempt
  therefore showed **"Failed to fetch"** in its `role="alert"` region. That came from the
  test environment, **not from production**: last week the same probe got Supabase's
  "Invalid login credentials". Nothing about live auth or the live database was verified
  this week.
- **The shared tester password was not used.** [`FREEZE_RELEASE.md`](../FREEZE_RELEASE.md)
  §1 (PREPIO-168) still says "Do not try the exposed password". This follows last week's
  decision.
- **Signed-in coverage instead:** a local `vite` build of `main` (`24e3b24`). A Playwright
  route mock answered every Supabase request with an in-memory PostgREST/Auth stub and
  **synthetic** data:
  - Stripe · Data Product Manager: ready, 7 questions.
  - Vitol · AI Product Manager: ready, with one past session and one needs-work flag on
    an unanswered question.
  - OpenAI · Solutions Architect: failed.
  - McKinsey · AI Consultant: processing, with server `progress_pct = 45` and
    `progress_step = "Analyzing interview reports"`.

  This covers layout, copy, client state and offline behaviour. It does **not** cover live
  backend behaviour, research quality or real latency.

**Coverage:**
- **Live, logged out:** landing and sample at 1280×900, iPhone 13 (portrait and
  landscape), Pixel 7, and 640 px (200% zoom stand-in). Also a Tab-order pass, computed
  contrast, `/auth` with an empty submit, 9 direct links (protected, removed and 404
  routes), and a cold load at 400 ms latency and 400 kbps.
- **Local signed-in build:** `/interviews`, `/new-interview` (keyboard pass, label audit,
  submitting Anthropic · Product Manager), the plan, the failed run, the reopened
  in-progress run (sampled for 70 s), and History before and after a session. Practice on
  iPhone 13: Favorite, Needs work, Save & Continue ×4, Skip, offline, back online,
  refresh, back button, landscape. Practice on desktop 1280×800: keyboard pass, then
  finishing a 3-question session.

**Not covered:** WebKit/Safari (only Chromium is installed), real devices, screen readers,
a real research run, and anything involving the production backend.

**Product changes since the last run:** none. `main` is still `24e3b24` (2026-12-06), and
the live bundle is still `index-Ci6AdApv.js`. No user-facing frontend code has merged since
#393 (2026-11-15).

Evidence: [`assets/2026-12-24/`](./assets/2026-12-24/). Every `-synthetic` capture uses
fictional data. No CV text appears anywhere.

## Overall product judgment

**About the same as last week. Nothing shipped, so nothing improved.** Every top-5 issue
from 12-17 that could be re-tested locally still reproduces. Tapping **Favorite** still
replaces the question and empties the answer box, and desktop **Save & Continue** is still
more than 600 px below the fold. This week's new findings are both about **honest system
status on the returning-user path**:
- **Reopening an in-progress run shows a fake progress bar.** "View progress" opens a page
  whose bar comes from a client timer. It ignores the server's real progress, reaches 95%
  in about 30 seconds and then stops. The same run shows a different number in the dialog
  that appears right after the user submits.
- **The interview card and History disagree on how many questions need work.**

**Most important user-facing risk:** still the Favorite question swap (12-17 #1). It
becomes a P0 the moment the PREPIO-170 flag migration is applied. The fix should land with
that migration or before it.

## Top 5 issues

### 1. Favorite (or any change to flags) re-shuffles practice: the question changes and the answer box empties
- **Severity:** P1 now, **P0 once PREPIO-170 lands** (repeat of 12-17 #1, still present).
- **Area:** practice
- **User scenario:** A user on their phone types part of an answer, then taps **Favorite**
  to come back to the question later.
- **What happened (local build, synthetic data, iPhone 13):** the counter still read
  **Q1/7**, but *"Why Stripe, and why a data product role…"* turned into *"Describe a
  disagreement with a data scientist…"*. The answer box was empty and Save & Continue was
  disabled. The favorited question came back later as Q6/7, marked "Favorited". The
  start-up swap also reproduced: in the first second after a direct link, Q1 changed by
  itself (*"Describe a disagreement…"* became *"Why Stripe…"*).
- **Why it matters:** "The question is the hero" and "practice should feel safe".
  Favorite is a headline action in the freeze scope, and here it destroys the user's place
  and their typed text.
- **Recommended fix:** unchanged from 12-17 ticket 1. Sample the session's question order
  **once** when the session starts and keep it in state. Treat flags and ratings as
  metadata lookups, not as dependencies of the sampling effect
  (`src/pages/Practice.tsx:751-873`).
- **Evidence:** `05-q1-before-favorite-iphone-synthetic.png` →
  `06-q1-after-favorite-iphone-synthetic.png`. Mock request log: one
  `POST user_question_flags`, then the visible question changed.

### 2. Reopening an in-progress run shows a fake progress bar that sits at 95%
- **Severity:** P1 (new). Trust and visibility of system status on a core flow.
- **Area:** research / loading
- **User scenario:** A user starts research, leaves as the dialog suggests ("You can leave
  this screen and keep an eye on progress from Your interviews"), and later taps **View
  progress** on the card.
- **What happened (local build, synthetic data):** **View progress** opens
  `/dashboard?searchId=…`, which shows "Building Your Prep Plan · Analyzing company data
  and building your prep plan… · N% complete". The server row said `progress_pct = 45`,
  step "Analyzing interview reports". The page showed **2% at 1 s, 35% at 10 s, then 95%
  at 30 s, 50 s and 70 s**. The cause is in `src/pages/Dashboard.tsx:900-927`:
  `progress` starts at 0, rises 1% every 500 ms and 5% per 3 s poll, stops at 95%, and
  never reads `search.progress_pct` or `progress_step`. The submit-time `ProgressDialog`
  does read them (`ProgressDialog.tsx:96-97`), so the same run reports two unrelated
  numbers depending on how the user got there. Every reopen also restarts the bar at 0%.
- **Why it matters:** this is the "fake precision" the routine warns about. A real run
  takes minutes, so the user spends most of it at a frozen "95% complete". That looks
  stuck, so users are likely to refresh or give up, and it hides the one honest signal
  the backend already sends.
- **Recommended fix:** drive this view from `search.progress_pct` and `progress_step`,
  ideally by reusing the `ProgressDialog` rendering, and delete the two timer effects. If
  `progress_pct` is null, show an indeterminate bar with the step text and no percentage.
- **Evidence:** `03-reopened-run-95pct-desktop-synthetic.png` (captured at 70 s; server at
  45%). Sample log: `1s=2% 10s=35% 30s=95% 50s=95% 70s=95%`.

### 3. Desktop: Save & Continue sits ~600 px below the fold
- **Severity:** P1 (repeat of 12-17 #2, still present).
- **Area:** practice / desktop
- **User scenario:** A desktop user answers a question and looks for the save button.
- **What happened (local build, synthetic data, 1280×800):** **Save & Continue** is at
  **y≈1413**, below the whole "Interviewer focus / Great answers include / Watch out for /
  Answer angle / Suggested outline / They may ask" panel. Last week it was at y≈1228 with
  less coaching content, so its position grows with guidance length. The `sticky bottom-0`
  bar still can't stick, because its wrapper (`Practice.tsx:3287`) is exactly as tall as
  the bar. On keyboard, 18 Tabs from the page start never reach it.
- **Why it matters:** "If the user has to hunt for the question or save button, the layout
  has failed."
- **Recommended fix:** unchanged from 12-17 ticket 2. Put `sticky` on the wrapper, or
  render the bar directly in the page container.
- **Evidence:** `07-practice-desktop-1280x800-synthetic.png`. Measured:
  `Save & Continue 142x44 at y=1412.75, viewport height 800`.

### 4. Interview card and History disagree on how many questions need work
- **Severity:** P2 (new)
- **Area:** history / dashboard
- **User scenario:** A user marks a hard question **Needs work** and taps **Skip** to come
  back to it later. This is exactly the routine's script B. Later they open History to see
  what to revisit.
- **What happened (local build, synthetic data):** the Vitol card on `/interviews` says
  **"1 question still needs work · Practice these"**. `/history` says **Needs Work 0 —
  Questions still marked for review**, and the Vitol session row says **"0 needs work"**.
  In code, `getInterviewSummaries` (`searchService.ts:306-331`) counts every needs-work
  flag on the plan's questions, plus answers the user rated ≤2. History
  (`getPracticeOverviewStats`, `searchService.ts:973-993`, and `History.tsx:30-59`)
  counts a flag only when the question also has a saved answer in a completed session. A
  question flagged and then skipped therefore disappears from History.
- **Why it matters:** recognition over recall, and "history should help users resume". The
  user did the right thing by flagging the question for later, and the surface built for
  review says there is nothing to review.
- **Recommended fix:** use one shared helper for "needs work" on both surfaces. The
  natural definition is "flagged needs-work, or self-rated ≤2, on any question in the
  plan". If History must stay session-scoped, add a separate line such as "1 flagged
  question not yet answered".
- **Evidence:** `02-interviews-desktop-synthetic.png` (card: 1 needs work) vs
  `04-history-needs-work-0-desktop-synthetic.png` (stats: 0, session: 0), same synthetic
  state.

### 5. The answer field is still labelled "Quick notes", has no accessible name, and shows a false "Saving draft…"
- **Severity:** P2 (repeat. It was the 11-12 P1. Moved down this week only because the
  issues above are more urgent.)
- **Area:** practice / copy / accessibility
- **User scenario:** A user reaches Q1 and looks for where to write the answer.
- **What happened (local build):** on both layouts, the only answer textarea is headed
  "Quick notes", with "Saved on this device while you practice." and the placeholder
  "Jot the beats you want to hit…" (mobile) or "Capture bullet points or timing cues…"
  (desktop). The label audit finds **no `<label>` and no `aria-label`** on it. Its status
  reads **"Saving draft…"** on an empty box as soon as the question loads, and the text
  stays visible while offline. The desktop drawer above it says "Write and save your
  answer", and the intro hint says "Type your answer or quick bullets", which contradicts
  the label.
- **Why it matters:** writing the answer is the core action. A field that looks like a
  scratchpad invites throwaway effort, and screen-reader users hear only "edit text".
- **Recommended fix:** call it "Your answer" and give the textarea that accessible name.
  Use an answer prompt as the placeholder. Show "Saving draft…" only after the user types,
  and "Saved on this device" once the draft is saved.
- **Evidence:** `05-…`/`06-…` (mobile), `07-…` (desktop). Label audit output:
  `TEXTAREA placeholder="Capture bullet points or timing cues…" label=NONE aria=null`.

### Also observed (not in the top 5)

**New this week**
- **A finished interview still says "In progress · Continue practice"** (P3).
  - After answering 3 of 3, the Vitol card reads "In progress · 3 of 3 answered · 100% ·
    Continue practice". There is no completed state (`searchService.ts:331`).
  - The "1 question still needs work · Practice these" link on the same card is the real
    next step, so it should be the primary button once everything has an answer.
- **The mobile header "Sign in" button is 71×36 px** on iPhone 13 and Pixel 7 (P3).
  - It is below the 44 px minimum and is the primary signed-out action in the header.
  - The in-page buttons do meet 44 px.

**Repeats confirmed again this week**
- **Refresh mid-practice drops the user on setup**, and that screen still says "10
  questions · Jump in with 10 shuffled questions" for a 7-question plan (`08-…`).
- **Phone landscape (844×390) uses the desktop layout.** Favorite and Needs work are
  32×28 px, "Notes info" is 16×16, "Dismiss" is 44×16, and a "Swipe left to skip, right
  to favorite" hint appears in this non-touch layout (`09-…`).
- **On mobile, Favorite and Needs work start hidden under the fixed answer panel.** The
  user has to scroll the question card to reach them (`05-…`).
- **The research-failure page still says** "Error Loading Interview Research · Search
  processing failed. Please try again." It names neither the run nor the inputs
  (`Dashboard.tsx:885`).
- **Live landing:**
  - The sample plan is collapsed, while the copy says "Explore a fixed example below".
  - On a slow connection the page is still blank at 1.5 s and at 4 s, and shows content
    by about 8 s.
  - Primary CTA contrast is still **3.91:1**, the wordmark is 3.85:1, and the body and
    helper text are exactly 4.50:1.
- **Live `/auth`:**
  - The h1 is "Prepio".
  - "By continuing, you agree to the current Prepio terms and privacy policy" links to
    nothing; the only links are the skip link, the logo and "Back to home".
  - "Resend verification email" still appears in this invite-only app.
  - An empty submit relies on the browser's native bubbles: `aria-invalid` and
    `aria-describedby` are null.

**Working well**
- Direct links to all 6 protected routes redirect to `/auth`. `/profile` and `/pricing`
  return an honest 404.
- No horizontal scroll at 390, 412, 640 or 750 px. Focus is visible on every element
  reached by Tab on `/`, `/new-interview` and desktop practice.
- `/new-interview`:
  - Company is a required, properly labelled field.
  - The CTA becomes "Research Anthropic →" once a company is entered.
  - The CV-privacy line is clear.
  - Submitting shows "Research Started!" plus a dialog saying it is safe to leave.
- The offline banner is clear: Favorite, Needs work and Save are disabled while offline,
  and typed text is kept.
- The completion screen ("Review your answers" with a self-check rubric and flags) is
  calm and useful.

## Journey scorecard

| Area | Score | Δ vs 12-17 | Notes |
|---|---:|:---:|---|
| First-time understanding | 4 | = | Honest fictional sample; still collapsed; blank page for 4+ s on a slow load. |
| Research entry | 4 | = | Company-only start, dynamic CTA, clear privacy copy; tested locally. |
| Research progress/loading | 2 | ▼ | Submit dialog uses real progress, but "View progress" shows a fake timer that freezes at 95%. |
| Generated output clarity | 3 | = | Plan page clear (summary, "Start here" stage, confidence); not exercised live. |
| Practice mode | 2 | = | Favorite swap and desktop Save below the fold both still reproduce; "Quick notes". |
| Mobile usability | 3 | = | Portrait targets ≥44 px and offline handling strong; landscape uses the desktop layout; header Sign in 36 px. |
| Resume/profile trust | 3 | = | CV privacy line good; terms/privacy sentence on sign-in still unlinked. |
| Dashboard/history/resume | 3 | ▼ | Clear cards, but needs-work counts disagree with History; no completed state; refresh loses the session. |
| Error/empty states | 2 | = | Offline excellent; research failure generic. |
| Accessibility | 2 | = | Primary CTA 3.91:1; unlabelled answer field; `/auth` h1 is the brand. |
| Copy quality | 3 | = | Mostly direct; "Quick notes", "10 questions", desktop swipe hint, "In progress" at 100%. |

Both ▼ come from new measurements on paths not tested before, not from product changes.

## Regression check

- **No regressions from new merges.** `main` and the live bundle are unchanged since
  2026-12-06. No user-facing frontend code has merged since #393 (2026-11-15).
- **Coverage got worse:** the production Supabase host was unreachable from this sandbox,
  so live sign-in feedback could not be re-checked. Last week it could.
- **Risk ahead of a release, not a regression:** applying the PREPIO-170 migration without
  fixing issue #1 turns every Favorite or Needs work tap into a question swap.
- **Still open from earlier runs:**
  - the Favorite and start-up question swap (12-10 #1 / 12-17 #1)
  - the desktop Save position (12-17 #2)
  - the slow-load blank page (12-17 #3)
  - the unlinked terms on `/auth` (12-17 #4)
  - primary contrast (12-17 #5)
  - the "Quick notes" label (since 11-12)
  - refresh losing the session
  - the research-failure copy
  - the collapsed landing sample

## Recommended tickets (ready to file, not auto-filed this run)

Not filed automatically: this run is unattended, and the freeze asks a human to triage new
work. **12-17 tickets 1–6 still apply unchanged.** Tickets 1 (sample practice order once)
and 2 (make the desktop action bar sticky) remain the highest priority. The new tickets
below add to that list; they don't replace it.

1. **[Bug · area:research-pipeline] Drive the reopened-run progress view from server
   progress.**
   - In `src/pages/Dashboard.tsx:900-927`, remove the two timer effects, the +5 per poll
     and the +1 every 500 ms.
   - Render `search.progress_pct` and `search.progress_step`, ideally through the same
     component `ProgressDialog` uses. With no `progress_pct`, show an indeterminate bar
     and the step text, with no percentage.
   - *Acceptance:* with a mocked search at `progress_pct = 45`, the page shows 45% and the
     server step text, and the number never changes unless the server value does.
2. **[Bug · area:practice] Use one definition of "needs work" on Interviews and History.**
   - Extract a shared helper from `getInterviewSummaries` (flag, or self-rating ≤2, on any
     question in the plan). Use it in `getPracticeOverviewStats` and in the History
     session rows, or label the session-scoped count as such.
   - *Acceptance:* a Vitest case where a question is flagged needs-work but never answered
     counts 1 on both surfaces.
3. **[Improvement · area:practice] Add a completed state to interview cards.**
   - When `practicedQuestions === totalQuestions`, show "All questions answered" instead
     of "In progress".
   - If `needsWorkCount > 0`, make "Practice needs-work questions" the primary CTA.
     Otherwise use "Practice again".
   - *Acceptance:* a 3-of-3 card never says "In progress" or "Continue practice".
4. **[Improvement · area:practice] Make the answer field the answer** (carries the 11-12
   ticket forward, now with an a11y acceptance check).
   - Rename "Quick notes" to "Your answer" in both layouts and give the textarea that
     accessible name.
   - Show "Saving draft…" only after a keystroke.
   - *Acceptance:* axe reports no unlabelled form control on `/practice`, and no "Saving"
     text renders on an empty box.
5. **[Improvement · area:landing] Raise the mobile header "Sign in" button to a 44 px
   target.**
   - Currently 71×36 on iPhone 13 and Pixel 7.
   - *Acceptance:* every visible button on `/` at 390 px is ≥44 px tall.

## Note for the owner

- **Unmerged review PRs:** there are now four open UX-review PRs (#418, #421, #423 and this
  one), each re-reporting mostly the same open issues. Merging them or closing all but the
  newest would keep the audit trail readable.
- **Live signed-in coverage:** the blocker hasn't changed since last week. Rotate the
  exposed tester password (PREPIO-168), create a synthetic invite-only reviewer account,
  and pass its credentials to the routine through an environment secret.
- **Backend reachability:** this week the sandbox also couldn't reach the Supabase host.
  The environment's network policy must allow it before the live backend can be tested.

---

Capability: live browser verified (logged-out surfaces only; signed-in surfaces verified
against a local build of `main` with synthetic mocked data; production backend unreachable
from this sandbox)
