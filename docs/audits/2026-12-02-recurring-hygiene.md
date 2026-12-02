# Recurring hygiene review — 2026-12-02

## Summary

This review checks `main` at `ee3ea7b`. No source has merged since 2026-11-18, so
the code is the same as in the 2026-11-18 and 2026-11-25 reviews. Both of those
notes are still open as unmerged PRs (#408, #412). This run does not repeat their
work. It covers three things:

1. **Dependency advisories changed.** `npm audit` went from 23 (2026-11-25) to
   **27**. It now includes one **critical** (`cross-spawn`, dev-only) and two
   **high** advisories on `react-router` 7.18.4. `react-router` ships in the app
   bundle, but neither advisory can be reached in how Prepio uses it (details
   under Medium).
2. **A known finding is now tracked.** The 2026-11-18 review found that
   lookalike and single-word domains get high trust, but could not file it (the
   Linear free-issue limit). It is now filed as
   [PREPIO-196](https://linear.app/qiuyue/issue/PREPIO-196), after a fresh probe
   on `main`.
3. **The one High is still open.** The pre-redaction CV screenshot is still
   publicly fetchable through the GitHub API at commit `79c2097` (146,389 bytes).
   This is PREPIO-145. The PII is not reproduced here.

There is also a process problem: **ten recurring-hygiene notes plus several fix
PRs are open and unmerged** (oldest is #374, 2026-10-14). `CLAUDE.md` also says
"Do not add … recurring audits". The owner should decide whether this schedule
should keep running during the freeze (see Questions).

## Commands run

- `npm install`: **pass** (SessionStart hook, 748 packages).
- `npm run lint`: **runs, 49 problems** (40 errors, 9 warnings). These are the
  same pre-existing problems as before. Lint is informational in CI.
- `npm run typecheck`: **pass at baseline**: app 61, node 0.
- `npm run typecheck:functions`: **pass at baseline**: 19 Deno errors. The
  proxy allowed the remote imports this run.
- `npm run build`: **pass** (41 precache entries, 1243.85 KiB).
- `npm test`: **pass**: 63 files, 714 tests.
- `npm audit`: **27** (1 low, 18 moderate, 7 high, 1 critical). See Medium and Low.
- Secret scan (`git grep` for `sk-`, `tvly-`, JWT, `sb_secret_`, private-key,
  AWS key, `ghp_` and credentialed Postgres URL patterns): **clean**. The only
  match is `supabase/.temp/pooler-url`, which holds a `[YOUR-PASSWORD]`
  placeholder and no secret. PR #412 already untracks it.
- GitHub settings (Dependabot alerts, security updates, branch protection):
  **cannot be checked**. The session proxy and the app integration return 403.

## Findings

### Critical

- None. The `cross-spawn` critical is dev-only and affects Windows only (see Low).

### High

- [ ] **Production CV PII is still in Git history (PREPIO-145).** This is a
  carried finding, re-confirmed this run.
  - Evidence: `GET repos/…/contents/docs/audits/assets/2026-07-09/11-d-new-interview.png?ref=79c2097`
    returns the original 146,389-byte image. The working-tree copy was redacted
    in #342. History has not been rewritten. The repo is public.
  - Risk: a real person's contact details can be fetched by anyone who has the
    commit SHA.
  - Recommended fix: the owner runs a `git filter-repo`/BFG purge with a
    coordinated force-push, then asks GitHub support to clear cached views.
    **Do not run this unattended.**
  - Owner / next step: **PREPIO-145** (Todo). The owner must be present.

### Medium

- [ ] **Unrelated domains that share one word of the company name get
  `official_company` trust (PREPIO-196, newly filed).**
  - Evidence: a probe of `buildEvidenceLedger` on `main` (temporary test,
    deleted afterwards) returned `official_company`/high for each of these:
    `express.com` for "American Express", `capital.com` for "Capital One",
    `america.example` for "Bank of America", `street.io` for "Jane Street", and
    `acme.xyz` for "Acme". `acme.attacker.example` correctly returned
    `market_heuristic`/low, which confirms the PREPIO-184 fix (#375) works.
    The cause is in `classifyRetrievedSource`
    ([`evidence-ledger.ts:257–268`](../../supabase/functions/interview-research/evidence-ledger.ts)):
    it accepts a match on any single token, on any TLD.
  - Risk: this is a content-integrity problem, not a cross-tenant leak. An
    unrelated or lookalike page that ranks in Tavily results is presented to the
    model as official employer evidence. The match is narrower than before #375,
    so this is not a regression.
  - Recommended fix: for multi-word names, require a match on the compact form
    (for example `capitalone`), and add adversarial fixtures. The matching rule
    needs a product decision, because "Meta Platforms" must still match meta.com.
  - Owner / next step: **PREPIO-196** (Backlog, Quality & Maintenance). Related
    work is still open: PREPIO-194 (#413, user-content platforms) and the
    trailing-dot fix in #408.

- [ ] **The `react-router` 7.18.4 bundled in the app has two new high
  advisories.**
  - Evidence: GHSA-2rq8-3rm6-2w8f (a DoS during SSR document rendering) and
    GHSA-qhgm-jj2j-75wj (prototype pollution in the bundled turbo-stream
    deserializer). Both are fixed in 7.18.5. Prepio uses declarative
    `BrowserRouter` only
    ([`src/App.tsx:3`](../../src/App.tsx)). It has no SSR, data routers,
    loaders, actions or fetchers, so it never runs the vulnerable code paths.
  - Risk: low in practice. It is listed as Medium only because the package ships
    to users, and a later move to data routers would expose the bug.
  - Recommended fix: move the lockfile to `react-router(-dom)@7.18.5+`. This
    stays inside the existing `^7.18.4` range, so no manifest change is needed.
    The simplest route is to refresh the open lockfile PR **#389** rather than
    open a competing lockfile PR. This run makes no change because of the
    freeze rule against routine dependency PRs.
  - Owner / next step: the owner refreshes or merges #389, or approves a single
    patch bump. It takes under 30 minutes, so no Linear issue was filed.

### Low / clean-up

- [ ] **`cross-spawn` 7.0.6 has a critical advisory (GHSA-ghv9-86vm-4v8m).** It is
  a command injection when spawning batch files, **on Windows only**. It reaches
  the project only through dev and build tools (`eslint`, and `workbox-build` →
  `glob` → `foreground-child`). CI runs on Linux and nothing ships to users.
  - Recommended fix: include 7.1.0 in the same lockfile refresh as `react-router`
    (#389). The update is inside the existing range.

- [ ] **The other `npm audit` items have no runtime path.** They are `vite`
  (dev server / `launch-editor`), `undici` (test-only through jsdom),
  `source-map-js`, `brace-expansion`, and `zod`. `zod` is a direct dependency
  that `src/` and `supabase/functions/` never import. #389 already patches most
  of them. Removing the unused `zod` dependency is a small follow-up (it was
  noted in #408).

- [ ] **The audit and fix PR backlog keeps growing.** These hygiene notes are
  unmerged: #374, #379, #381, #384, #388, #390, #394, #397, #408 and #412. These
  UX notes are unmerged: #376, #380, #409 and #414. These fixes are open:
  #389 (lockfile), #408 (trailing-dot trust fix), #413 (PREPIO-194) and #416
  (PREPIO-195). As a result, the security fixes in #408 and #413 are not on
  `main`, and each run re-derives the same findings.
  - Recommended fix: the owner merges or closes the note PRs, and reviews the
    two security fixes (#408's `hostFor` change, #413) first.

- [ ] **The GitHub security settings could not be verified.** Dependabot
  security updates are still unconfirmed. This carries over from 2026-11-14.
  No Dependabot PR is open. The `react-router` and `cross-spawn` advisories
  above have not produced an automatic PR, which is more weak evidence that the
  channel is off.

## Small fixes made in this run

- **No code changes.** The available small fixes already exist as open PRs:
  the trailing-dot fix (#408), the `supabase/.temp` untrack (#412) and the
  lockfile refresh (#389). Repeating them would only create merge conflicts.
- Filed **[PREPIO-196](https://linear.app/qiuyue/issue/PREPIO-196)**, the
  lookalike and single-word `official_company` trust finding that the
  2026-11-18 review could not file.
- This note and its index row.

## Deferred items

- **PREPIO-145**: owner-attended purge of the CV screenshot from history (High).
- **PREPIO-196**: matching rule for multi-word and lookalike domains (Medium, new).
- **PREPIO-194** (#413) and the trailing-dot fix (#408): authored fixes waiting
  on review.
- **`react-router` 7.18.5 and `cross-spawn` 7.1.0 lockfile patch**: fold into
  #389. Under 30 minutes, so no issue was filed.
- **PREPIO-98**: major dependency migrations (`zod` 4, `vite` 8). This is the
  existing tracker.

## Questions for product owner

- **Should this recurring hygiene schedule keep running during the freeze?**
  `CLAUDE.md` says "Do not add … recurring audits", and ten earlier notes are
  unmerged. Options: pause it until PREPIO-30, run it only after a merge
  changes `main`, or merge and close the backlog so each run starts from the
  previous note.
- **May a single lockfile patch for `react-router` 7.18.5 land during the
  freeze**, either inside #389 or on its own? It is not exploitable today, but
  it is the only advisory on a package that ships to users.

## Next review focus

1. **Skip unless `main` moves.** The next run is only useful after one of
   #408, #413, #416 or #389 merges. Then re-probe `classifyRetrievedSource`
   with the PREPIO-196 fixtures, plus trailing-dot and user-content hosts.
2. **The PREPIO-145 purge.** When it lands, confirm `79c2097` (or its
   rewritten successor) no longer serves the 146,389-byte image through the
   contents API.
3. **PREPIO-195 (#416, Urgent).** When it merges, review how stage resolution
   handles questions with no stage, and check the error paths it adds for
   user-safe messages.
