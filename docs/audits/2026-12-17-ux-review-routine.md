# Prepio UI/UX Review — 2026-12-17 (recurring routine)

Weekly UX-review routine. Immediate baseline: the 2026-12-10 run (PR #421, not yet
merged). The last merged baseline is
[`2026-11-12`](./2026-11-12-ux-review-routine.md). Operating contract:
[`UX_REVIEW_ROUTINE.md`](./UX_REVIEW_ROUTINE.md).

## Capability check: live browser verified (guest only) + local signed-in build

- **Playwright Chromium: PASS.** Pre-installed; plain `chromium.launch()`.
- **Live app: PASS.** `https://prepio.qiuyue.dev/` returned `200`.
- **Signed-in flows were NOT run against production this week.** The routine prompt
  supplies the shared tester credentials, but
  [`FREEZE_RELEASE.md`](../FREEZE_RELEASE.md) §1 (PREPIO-168) says that account's password
  is exposed and must be rotated, and says **"Do not try the exposed password."** An
  unattended run should not override that. Earlier runs did sign in; the owner should
  decide whether to rotate the password and give the routine a synthetic account through
  a secret.
- **Signed-in coverage instead:** the current `main` frontend (`24e3b24`) ran locally
  (`vite`), with every Supabase request answered by a Playwright mock that held
  **synthetic** data: Stripe · Data Product Manager (6 questions, ready), OpenAI ·
  Solutions Architect (failed), McKinsey · AI Consultant (in progress). That covers
  layout, copy, client state and offline behaviour. It does **not** cover live backend
  behaviour, research quality or real latency. Findings that depend on it say so.

**Coverage:** live, logged out: landing and sample on desktop 1280×900, iPhone 13 and
Pixel 7. Also `/auth` (empty submit, wrong password with a non-existent
`@example.invalid` address, forgot password), direct links to 8 protected or removed
routes, 404, a cold load at 400 ms / 400 kbps, a Tab-order pass, computed contrast, and
640 px width as a stand-in for 200% zoom. Local signed-in build: `/interviews`,
`/new-interview`, the plan, the failed-run page, empty History, and practice on
iPhone 13 and desktop (typing, Favorite, Needs work, Save & Continue ×3, Skip, offline
save, back online, refresh).
**Not covered:** WebKit/Safari (only Chromium is installed), real devices, screen readers,
a real research run, and anything involving the production database.

**Product changes since the last run:** none. `main` is unchanged since 2026-12-06
(`24e3b24`). The last user-facing frontend change is #393 (UTC start dates on interview
cards).

Evidence: [`assets/2026-12-17/`](./assets/2026-12-17/). Every signed-in capture uses
fictional data. No CV text appears anywhere.

## Overall product judgment

**Roughly the same as last week. Nothing shipped, so the experience can't have
improved.** The logged-out surface is still honest and calm, but it is sparse: the sample
is collapsed, and on a slow connection the first 4+ seconds are a blank white page. The
useful new result is a **confirmed root cause for last week's top issue**, where the
practice question swaps and typed text disappears. The sampling effect in `Practice.tsx`
re-randomises the question set every time `questionFlags` changes. That happens once
when flags finish loading (last week's start-up swap), and it will happen **on every
Favorite or Needs work tap** once the PREPIO-170 flag migration is applied. Today those
taps fail with a 400, which hides the problem. **Most important user-facing risk:** if
PREPIO-170 ships before this fix, the release turns a failing toast into "tapping the
star replaces my question and empties my answer", on the action the freeze scope
promises. Desktop practice also hides **Save & Continue below the fold**, because its
sticky bar can't stick.

## Top 5 issues

### 1. Any change to flags re-shuffles the practice set: the question is replaced and the answer box empties
- **Severity:** P1 now. It becomes a **P0** the moment PREPIO-170 lands, because then
  every Favorite or Needs work tap triggers it.
- **Area:** practice
- **User scenario:** A user types part of an answer to Q1, then taps **Favorite** (or
  **Needs work**) to come back to it later.
- **What happened (local build, synthetic data, 4/4 runs on iPhone 13):** after the
  Favorite write succeeded, the card still showed **Q1/6**, but the question was a
  different one. For example, *"Design a metric…"* became *"Why Stripe…"*, and *"Walk me
  through…"* became *"Design a metric…"*. The answer box was empty, the timer reset, and
  Save & Continue was disabled. The typed text is still held under the old question's
  id, but that question has moved elsewhere in the list. With a real plan (40 questions,
  sample of 10) it can drop out of the session entirely.
- **Root cause (confirmed in code):** the effect that builds and samples `questions`
  (`src/pages/Practice.tsx:751-873`) lists `questionFlags` and `lowRatedQuestionIds` in
  its dependencies. Quick Start uses random sampling (`sessionSampler.sampleQuestions`),
  and Custom can turn on `appliedShuffle` (`:837-844`). So every flags update draws a new
  random set. Two triggers:
  1. **Start-up (last week's #1, now explained):** the flags fetch
     (`setQuestionFlags` at `:723`) and the low-rated-ids fetch (`setLowRatedQuestionIds`
     at `:742`) both resolve asynchronously. Each can land after the first sample has
     rendered, and each one draws the set again. Live latency makes this visible; locally the fetch
     finished before the textarea appeared.
  2. **Every flag toggle:** a successful write calls `setQuestionFlags` (`:1391`,
     `:1410`), and the set is drawn again. Production hides this today only because the
     write returns `400 / 42P10` (PREPIO-170, last confirmed live on 12-10).
- **Why it matters:** "The question is the hero" and "practice should feel safe".
  Favorite is one of the freeze release's headline actions. Shipping the migration as it
  stands makes that action destroy the user's place.
- **Recommended fix:** draw the session's question order **once** per session start and
  keep it in a ref or state (an id list). Apply flag and rating changes as metadata
  lookups, not as inputs to the sampling effect. Only the "favorites only" and "needs
  work only" filters should re-filter, and only when the user changes them. **Fix this
  before, or together with, the PREPIO-170 migration.**
- **Evidence:** `05-fav-before-iphone-synthetic.png` → `06-fav-after-iphone-synthetic.png`
  (same Q1/6, different question, empty box). Probe log: question before / after
  Favorite, 4 runs.

### 2. Desktop: Save & Continue is below the fold, and its "sticky" bar never sticks
- **Severity:** P1 (newly identified; the code is from 2026-08-31, so not a regression)
- **Area:** practice / desktop
- **User scenario:** A desktop user (the "main working environment") answers a question
  and looks for the save button.
- **What happened:** at 1280×900 and 1440×800, **Save & Continue starts at y≈1228**,
  under the full "Interviewer focus" coaching panel. Nothing on screen tells the user to
  scroll. The bar has `sticky bottom-0`, but `BottomPracticeNav` sits inside a
  `<div className="flex justify-center">` (`Practice.tsx:3287`) that is exactly as tall
  as the bar, so sticky has nowhere to move. Real plans carry more signals per question
  than this synthetic one, so the bar will sit even lower.
- **Why it matters:** the brief says outright: "If the user has to hunt for the question
  or save button, the layout has failed." Together with last week's collapsed answer
  drawer from Q2 on, the desktop user has to find both the answer box and the save button.
- **Recommended fix:** move `sticky` onto the wrapper, or render the nav directly in the
  page container, so it pins at `bottom-4`. Check that at 1280×800 the button is visible
  without scrolling.
- **Evidence:** `07-practice-desktop-save-below-fold-synthetic.png`. Measured button
  bounds: `Save & Continue 142x44 top=1228 pos=relative`.

### 3. A slow first load shows a blank white page for 4+ seconds
- **Severity:** P2
- **Area:** landing / loading
- **User scenario:** A first-time invited user opens the link on a weak mobile
  connection.
- **What happened (live):** at 400 ms latency and 400 kbps, iPhone 13, the page was
  **completely blank at 1.5 s and at 4 s**. Content appeared at about 8 s. The landing
  needs about 172 KB of main JS plus 15 KB of CSS before it shows anything, because the
  HTML has no static shell.
- **Why it matters:** visibility of system status. The first-time user can't tell whether
  the link works, and this is the moment they decide whether to trust the product.
- **Recommended fix:** put a static shell in `index.html` (brand, headline, one-line value
  statement, background colour) that React replaces on hydrate. Optionally preload the
  main chunk. The aim is something meaningful within 1.5 s on a slow connection.
- **Evidence:** `03-slow-3g-blank-at-4s.png`. Asset sizes from the run's Resource Timing.

### 4. Sign-in asks the user to agree to terms and a privacy policy that aren't linked
- **Severity:** P2 (trust; new finding)
- **Area:** auth / copy / trust
- **User scenario:** An invited user decides whether to sign in and later paste a CV.
- **What happened (live):** `/auth` and the reset view both say *"By continuing, you agree
  to the current Prepio terms and privacy policy."* The page has only three links (skip
  link, logo, Back to home). Neither policy is linked anywhere. Other auth issues seen
  live: the page `<h1>` is the brand ("Prepio"), not "Sign in" (repeat). *"Sign in with
  your invited account"* appears twice in the same card. **Resend verification email**
  appears in an invite-only app where users don't sign up. The redirect note *"Continue
  to Practice."* is `role="alert"`, so screen readers announce it like an error.
- **Why it matters:** the user is about to give the product their CV. Agreeing to a
  policy they can't read is a trust problem, and possibly a compliance one.
- **Recommended fix:** link both documents, or drop the sentence until they exist.
  Change the h1 to "Sign in". Remove the duplicate line. Move "Resend verification email"
  behind "Having trouble?" or remove it. Make the redirect note `role="status"`.
- **Evidence:** `02-auth-iphone13.png`. Link inventory: `Skip to main content→#main-content`,
  `Prepio→/`, `Back to home→/`.

### 5. Primary buttons and brand text fail WCAG AA contrast
- **Severity:** P2 (accessibility; newly measured. The helper-text failure is a repeat.)
- **Area:** accessibility
- **User scenario:** A user in bright light, or with low vision, reads the main
  call-to-action.
- **What happened (live, computed):** white 14 px text on the primary green measures
  **3.91:1** on every primary CTA sampled: *View/Hide sample plan*, *Sign in to prepare
  your interview*, *Sign In*. The same green as 14 px link text is also 3.91:1: *Forgot
  password?*, *Resend verification email*. The 18 px "Prepio" wordmark is 3.85:1, the
  "Free · Invite-only" pill is 4.06:1, and the `/auth` subtitle is 4.42:1. AA needs
  4.5:1 for text this size.
- **Why it matters:** the failing text is the most important action on every page.
- **Recommended fix:** darken the `--primary` token (or the button text weight/size)
  until white-on-primary is ≥4.5:1. Re-check green link text against the page
  background. One token change fixes all of them.
- **Evidence:** contrast probe output on `/` and `/auth` (iPhone 13).

### Also observed (not in the top 5)
- **Mobile Quick Start says "10 questions" for a 6-question plan** (new, P3). After a
  refresh, setup reads *"10 questions · Jump in with 10 shuffled questions"*
  (`Practice.tsx:104`, `:2157` hard-coded). Desktop correctly says *"6 shuffled
  questions"* (`:2413`). `08-reload-setup-10-questions-iphone-synthetic.png`.
- **A desktop practice hint says "Swipe left to skip, right to favorite"** (new, P3).
  `HintBanner` renders in the desktop layout (`Practice.tsx:3113`), where swiping isn't
  possible.
- **Interview cards say "Started 2026-12-10 (UTC)"** (#393, P3 copy). This fixes last
  month's identical-cards problem, but an ISO date with "(UTC)" reads like a developer
  string. "Started 10 Dec" is enough. The fallback "Start date unavailable" is noise;
  showing nothing would be better. `04-interviews-desktop-synthetic.png`.
- **Saving an answer gives no visible confirmation** (P3). After Save & Continue, the next
  question loads and the status resets to idle (`Practice.tsx:912`). "Answer saved"
  never shows for the answer that was just saved. The "3 answered" counter is the only
  signal, and on mobile it isn't shown.
- **Repeats, confirmed again in the local build:** the answer field is labelled "Quick
  notes", the textarea has no accessible name, "Saving draft…" shows on an empty box for
  the full 5 s debounce (`AUTOSAVE_DELAY_MS = 5000`), mobile Favorite/Needs work sit
  under the fixed answer panel (visible in `06-…`), refresh mid-practice drops the user
  on setup, the research-failure page still says *"Error Loading Interview Research ·
  Search processing failed. Please try again."*, the landing sample is still collapsed
  while the copy says "below", and the live wrong-password error is Supabase's raw
  *"Invalid login credentials"*.
- **Working well:**
  - The guest sample is honest ("fictional… not verified questions… No live research
    runs").
  - Direct links to `/interviews`, `/practice?searchId=…`, `/history`, `/dashboard` and
    `/search/:id` all redirect to `/auth`.
  - `/profile` and `/pricing` return an honest 404.
  - No horizontal scroll at 390, 412 or 640 px.
  - Focus is visible on buttons, and Tab order matches visual order on `/` and `/auth`.
  - Both auth inputs have real labels and correct `autocomplete`.
  - Offline practice is excellent: a clear banner, Save disabled, the draft kept, and
    Save works again once back online (`09-offline-iphone-synthetic.png`).
  - Empty History explains where unfinished answers live.
  - Interview cards show state, progress and a single next step.

## Journey scorecard

| Area | Score | Δ vs 12-10 | Notes |
|---|---:|:---:|---|
| First-time understanding | 4 | = | Honest fictional sample; still collapsed. A slow load shows a blank page first. |
| Research entry | 4 | = | Unchanged code (local render): company-only start, privacy copy. Not exercised live. |
| Research progress/loading | 3 | = | Not exercised this week (no live run); carried over. |
| Generated output clarity | 3 | = | Not exercised live; carried over. |
| Practice mode | 2 | = | Root cause of the question swap confirmed; desktop Save below the fold; "Quick notes" label. |
| Mobile usability | 3 | = | Portrait controls ≥44 px and offline handling strong; flags under the panel; "10 questions" mismatch. |
| Resume/profile trust | 3 | ▼ | Unlinked terms/privacy on sign-in. CV paste copy unchanged (not exercised live). |
| Dashboard/history/resume | 4 | = | Clear cards with dates; refresh still loses the session. |
| Error/empty states | 2 | = | Offline and empty states excellent; research failure generic; raw auth error. |
| Accessibility | 2 | ▼ | Primary CTA contrast 3.91:1 (newly measured); unlabelled answer field; `/auth` h1 is the brand. |
| Copy quality | 3 | = | Mostly direct; "Quick notes", "(UTC)", desktop swipe hint, "10 questions". |

The two ▼ come from new measurements, not product changes. Nothing shipped this week.

## Regression check

- **No regressions caused by new merges.** No frontend code changed since #393
  (2026-11-15). `main` has been static since 2026-12-06.
- **Risk ahead of a release, not a regression:** applying the PREPIO-170 migration
  without fixing #1 will turn every Favorite and Needs work tap into a question swap.
- **Still open from earlier runs:** flag writes (PREPIO-170), the start-up question swap
  (12-10 #1, root cause now known), the collapsed desktop answer drawer on Q2+, the
  completion dialog hiding View results, the "Quick notes" label, refresh losing the
  session, the research-failure copy, 4.06:1 helper text, and the collapsed landing
  sample.

## Recommended tickets (ready to file, not auto-filed this run)

Not filed automatically: this run is unattended, and the freeze asks a human to triage
new work. The 12-10 tickets still apply. #1 below **replaces** 12-10 ticket 1, because
the root cause is now known.

1. **[Bug · area:practice] Draw the practice question order once per session; don't
   re-sample when flags or ratings change.** Remove `questionFlags` and
   `lowRatedQuestionIds` from the sampling effect's dependencies
   (`Practice.tsx:861-873`). Store the sampled id order when the session starts, and
   apply favorites-only or needs-work-only filters only when the user toggles them.
   **Block PREPIO-170's migration on this.** *Acceptance:* a Vitest test where favoriting
   Q1 with sampling on leaves `questions[currentIndex].id` and the typed answer
   unchanged, and where a late flags fetch after mount doesn't change Q1.
2. **[Bug · area:practice] Make the desktop practice action bar actually sticky.** Move
   `sticky bottom-4` from `BottomPracticeNav` to its wrapper (`Practice.tsx:3287`), or
   remove the wrapper. *Acceptance:* at 1280×800, Save & Continue is in the viewport
   without scrolling on a question with full coaching content.
3. **[Improvement · area:auth] Link or remove the terms/privacy sentence on `/auth`, and
   tidy the auth copy.** Link real documents, or drop the sentence. Change the h1 to
   "Sign in". Remove the duplicate "Sign in with your invited account". Make the redirect
   note `role="status"`. Map "Invalid login credentials" to "That email and password
   don't match. Try again or reset your password." *Acceptance:* every policy the page
   mentions is a working link, and axe reports no h1 or role issues.
4. **[Improvement · area:landing] Add a static first-paint shell to `index.html`.**
   Brand, headline and a one-line value statement in plain HTML/CSS, replaced on
   hydrate. *Acceptance:* at 400 ms / 400 kbps, the landing headline is visible within
   2 s.
5. **[Improvement · area:infra] Raise the primary colour token to WCAG AA.** Darken
   `--primary` until white 14 px text on it is ≥4.5:1, and re-check primary-coloured link
   text on the page background. *Acceptance:* the contrast probe reports no primary
   button or link below 4.5:1 on `/` and `/auth`.
6. **[Bug · area:practice] Use the real question count in mobile Quick Start copy.**
   Replace the hard-coded "10 questions" (`Practice.tsx:104`, `:2157`) with
   `quickStartCount`, as desktop does. Hide the swipe hint on non-touch layouts.
   *Acceptance:* a 6-question plan says 6 on both layouts, and no swipe copy renders at
   ≥1024 px.

## Note for the owner

The routine prompt still carries the shared tester password that `FREEZE_RELEASE.md`
asks agents not to try. To get live signed-in coverage back: rotate it (PREPIO-168),
create a synthetic invite-only reviewer account, and give the routine its credentials
through an environment secret instead of the prompt text.

---

Capability: live browser verified (logged-out surfaces only; signed-in surfaces verified
against a local build of `main` with synthetic mocked data)
