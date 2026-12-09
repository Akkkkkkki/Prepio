# Recurring hygiene review — 2026-12-09

## Summary

Recurring hygiene and security review of `main` at `24e3b24` (2026-12-06). The last note
on `main` is [2026-11-14](./2026-11-14-recurring-hygiene.md). The runs dated 2026-11-18
through 2026-12-02 exist only as PRs: #408 is still open, and the rest were closed
unmerged on 2026-12-06. This note therefore compares against `main`, not against those PRs.

What changed on `main` since 2026-11-14:

| Merge | What it does | Review result |
| --- | --- | --- |
| #375 PREPIO-184 | `official_company` now matches the host's registrable label | Subdomain attack closed (re-probed). The residual cases below are still open. |
| #395 PREPIO-156 | Adds `role_family` and top-5 outcome fields to the `research_yield` log | Privacy-safe. `classifyRoleFamily` returns a fixed enum, so no `role` or `userNote` text reaches the log. `company` was already logged. |
| #393 | Shows UTC start dates on interview cards | Clean. Strict ISO parsing, falls back to "Start date unavailable". |
| #396, #401 | Offline evidence-integrity eval harness (`evals/research/`) | Clean. Offline fixtures only, no network or secrets. |
| #378 PREPIO-132 | `parseJsonResponse` turns a literal model `null` into the caller's fallback | Clean. It is test-covered and the parse-error log stays metadata-only. |
| #387, #392, #410, #415, #419 | Test-only additions | Clean. |

Owner activity on 2026-12-06: 13 audit-note PRs and three fix PRs were closed without
merging. The fix PRs were #413 (PREPIO-194), #416 (PREPIO-195) and #385 (PREPIO-101).
Five test PRs and #378 were merged. Four PRs are still open: #389 (lockfile security
refresh), #408 (2026-11-18 note plus the trailing-dot fix), #411 (tests for #408) and #418
(UX note).

Headline results:

- **All blocking CI gates pass**, including `typecheck:functions` (Deno), which ran
  in this environment.
- **The trailing-dot spoof is still live on `main`.** Its fix is only in open PR #408.
- **New dependency advisories.** `react-router` 7.18.4 has two new high advisories that
  are fixed in 7.18.5. `cross-spawn` has a new critical advisory that only affects
  Windows dev tooling. Neither is reachable in Prepio as it ships (see below).
- **PREPIO-145** (Git-history CV PII, Urgent) is still Todo. It was not re-verified:
  this shallow clone does not contain the blobs.

## Commands run

- `npm install`: **pass** (SessionStart hook; 748 packages).
- `npm run lint`: **runs**: 49 problems (40 errors, 9 warnings), the same count and
  pre-existing classes as before. Informational in CI.
- `npm run typecheck`: **pass at baseline**: app 61, node 0.
- `npm run typecheck:functions`: **pass at baseline**: 19 Deno errors.
- `npm run build`: **pass**: 41 precache entries, 1243.85 KiB.
- `npm test`: **pass**: 63 files, 729 tests. The rise from 494 / 58 is the eval harness
  and test-only PRs.
- `npm run test:e2e -- --trace off`: **pass**: 3 Playwright landing smoke tests.
- `npm audit`: 27 (1 low, 18 moderate, 7 high, 1 critical).
  `npm audit --omit=dev`: 5 (1 moderate, 4 high).
- Secret scan (`git grep` for OpenAI/Tavily/Stripe keys, JWTs, private keys and DB
  URLs with credentials): **clean**. The only match is a placeholder `[YOUR-PASSWORD]`
  in a tracked Supabase CLI temp file (Low finding below).
- Read-only probe of `buildEvidenceLedger` on a temporary copy of `evidence-ledger.ts`.
  The copy was not committed.

## Findings

### Critical

- None. The one critical `npm audit` entry (`cross-spawn`) only affects Windows dev
  tooling. It is listed under Low.

### High

- [ ] **Production CV PII in Git history (PREPIO-145).** Carried over. Not re-verified.
  - Evidence: the 2026-11-14 note confirmed the pre-redaction blob at `79c2097`. In
    Linear, PREPIO-145 is still Todo (Urgent), assigned to Qiuyue, last updated
    2026-11-24. No history rewrite has landed: the `main` SHAs match their merged PRs.
  - Risk: real personal data stays fetchable by commit SHA on a public repository.
    This blocks freeze exit.
  - Recommended fix: unchanged. The owner runs a history purge, coordinates the
    force-push and reviews exposure, following `docs/FREEZE_RELEASE.md` §1. Never
    run it unattended.
  - Owner / next step: **PREPIO-145** (Qiuyue). Together with **PREPIO-168**
    (credential rotation, Todo/Urgent), this is the gating security work for the freeze.

### Medium

- [ ] **Trailing-dot hosts bypass the registrable-label check. Still live on `main`; the
  fix exists only in open PR #408.**
  - Evidence: a probe on `24e3b24` classifies `https://attacker.monster./jobs` for
    company "Monster" as `official_company` / high. `hostFor` keeps the trailing
    dot, so `registrableLabel` reads the TLD as the employer label. The genuine
    `https://monster.com./jobs` is downgraded to `market_heuristic`. PR #408 strips the
    trailing dot and PR #411 adds tests on top of it. Both are open. The PREPIO-194
    description records this case as "already in flight".
  - Risk: content integrity, not a cross-tenant leak. This only matters where the
    company name is also a TLD that anyone can register (for example "Shop", "Zip" or
    "Monster"). The trustworthy evidence ledger is the core product promise.
  - Recommended fix: merge the `evidence-ledger.ts` hunk from #408 together with #411.
    #408 bundles the fix with an audit note, and the owner closed every other audit
    note PR on 2026-12-06. If #408 is closed the same way, the fix goes with it, so
    split the fix out or merge #408 deliberately.
  - Owner / next step: owner to decide on #408 and #411. As with any edge-function
    change, it reaches production only through the PREPIO-124 freeze deploy.

- [ ] **Remaining over-trust cases in the evidence ledger (PREPIO-194, PREPIO-196).**
  Carried over and tracked.
  - Evidence: re-probed on `24e3b24`. `acme.xyz` for "Acme", `capital.com` for "Capital
    One" and `sites.google.com/view/*` for "Google" all return `official_company` /
    high. PREPIO-196 is in Backlog. PREPIO-194 is **In Progress, but its only PR (#413)
    was closed without merging** on 2026-12-06, so its Linear status no longer matches
    the work.
  - Risk: the same content-integrity risk as above.
  - Recommended fix: as written in each issue.
  - Owner / next step: owner to move PREPIO-194 to Backlog or Canceled, or reopen the
    work. Status is not changed by hand from a hygiene run.

### Low / clean-up

- [ ] **`react-router` 7.18.4 has two high advisories, fixed in 7.18.5.** New this run.
  - Evidence: GHSA-2rq8-3rm6-2w8f (denial of service during SSR document rendering) and
    GHSA-qhgm-jj2j-75wj (prototype pollution in the vendored turbo-stream deserializer),
    both `>=7.0.0 <7.18.5`. Prepio is a Vite single-page app that uses declarative
    `<BrowserRouter>` (`src/App.tsx:81`). It has no SSR and no framework-mode data
    loaders, so neither code path is reachable. That conclusion rests on the advisory
    scope, not a proof-of-concept.
  - Recommended fix: a lockfile-only patch bump (7.18.4 → 7.18.5, inside the existing
    `^` range). Under the freeze, add it to the next owner-approved lockfile refresh
    (#389 does not include it) instead of opening a separate routine dependency PR.

- [ ] **`cross-spawn` 7.0.6 critical and high advisories (Windows only, dev tooling).**
  New this run.
  - Evidence: GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh and GHSA-w3gc-668g-rf8f. It is
    reached through `eslint` and `vite-plugin-pwa → workbox-build → glob`. CI runs on
    Ubuntu, and none of it ships in the bundle or the edge functions.
  - Recommended fix: a transitive lockfile refresh to `>=7.1.1` alongside the item above.

- [ ] **The direct `zod` dependency is unused and carries a high advisory.** Carried
  over from the unmerged 2026-11-18 note.
  - Evidence: `package.json` lists `zod ^3.23.8` under `dependencies`, but nothing in
    `src/` or `supabase/functions/` imports it. The only other copy comes from
    `eslint-plugin-react-hooks`, which is dev-only. GHSA-mrhx-c7xc-m3w5 is why it
    appears in `npm audit --omit=dev`.
  - Recommended fix: remove the direct entry in the same lockfile refresh.

- [ ] **Supabase CLI temp files are tracked although `.gitignore` ignores them.** New
  this run.
  - Evidence: six files under `supabase/.temp/` (`project-ref`, `pooler-url` and four
    version files) were committed in `f66d2a1`, before `.gitignore:15` started
    ignoring `supabase/.temp/`. Nothing in them is secret: the project ref already
    ships in the client bundle and the pooler URL has a `[YOUR-PASSWORD]` placeholder.
  - Recommended fix: run `git rm --cached -r supabase/.temp` **after the freeze
    deploy**. Untracking deletes the files from every checkout on the next pull, so
    `supabase db push` and `migration list` would stop working until someone runs
    `supabase link` again. That is why this run did not untrack them while the
    PREPIO-124 runbook is in progress. The freeze deploy wrapper itself passes
    `--project-ref` explicitly, so it is not affected.

- [ ] **Stale numbers in CLAUDE.md. Fixed in this run.**
  - Evidence: it said "427 tests / 49 files" and an app typecheck baseline of 62. The
    real values are 729 / 63 and 61 (`scripts/check-typecheck-baseline.sh:11`).

- [ ] **Carried: `npm audit` is not a CI step, and there is no proof that the
  Dependabot security-update channel works.** No change. See the 2026-11-14 note.

## Small fixes made in this run

- `CLAUDE.md`: corrected the test count (729 / 63) and the app typecheck baseline (61).
- This note, plus its row in `docs/audits/README.md`.

No source, dependency or schema changes. The trailing-dot fix already exists in #408,
and the other fixes are either dependency PRs the freeze pauses or the
`supabase/.temp` untracking, which waits for the freeze deploy.

## Deferred items

- **PREPIO-145 / PREPIO-168**: history purge and credential rotation. Owner, Urgent.
- **#408 + #411**: trailing-dot fix. Waiting on an owner merge decision.
- **PREPIO-194, PREPIO-196**: remaining ledger over-trust cases. PREPIO-194's status
  needs updating.
- **Lockfile security refresh**: `react-router` 7.18.5, `cross-spawn` ≥7.1.1, and
  removing the direct `zod` entry. Fold it into #389 or the next owner-approved
  refresh. Under 30 minutes, so no new Linear issue; PREPIO-98 covers the major
  versions.
- **Untrack `supabase/.temp/`** after the PREPIO-124 deploy. Under 30 minutes, so no
  new Linear issue.
- **`npm audit` as a CI step / Dependabot security channel**: carried.

## Questions for product owner

- **Should recurring hygiene notes keep arriving as PRs?** On 2026-12-06 you closed
  13 audit-note PRs without merging, and CLAUDE.md says "Do not add … recurring
  audits". If you want the notes somewhere else (a Linear document, or a PR only
  when there is a High finding or a code fix), say so and future runs will follow
  that. This PR is safe to close without merging; the findings are summarised above.
- **#408**: merge it, or should the trailing-dot fix be split into its own PR? It is
  the only unmerged security fix for a finding that is still live.

## Next review focus

1. **Freeze gates**: PREPIO-145, PREPIO-168 and PREPIO-124 progress. Merged code is
   not deployed code.
2. **The fate of #408 / #411.** Once they merge, re-probe the trailing-dot cases.
3. **The next lockfile refresh**: confirm that it clears the `react-router` and
   `cross-spawn` advisories without moving the typecheck baselines.
