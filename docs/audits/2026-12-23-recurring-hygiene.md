# Recurring hygiene review — 2026-12-23

## Summary

This run reviewed `main` at `24e3b24` (2026-12-06). `main` has not moved since the
[2026-12-09 run](https://github.com/Akkkkkkki/Prepio/pull/420). That note is still an
open PR and is not on `main`. The last note on `main` is
[2026-11-14](./2026-11-14-recurring-hygiene.md). Because there is no new source to
review, this run re-checks the open items against the live repository. It also
records one new verified fact.

**New this run: Dependabot alerts are disabled on the repository.**
`GET /repos/Akkkkkkki/Prepio/dependabot/alerts` returns HTTP 403 with the message
"Dependabot alerts are disabled for this repository". Dependabot security updates
cannot run without alerts. So the comment in `.github/dependabot.yml` ("security
updates remain enabled") is wrong for the live repo, and no automated advisory
channel exists. This settles the question the last three runs left open. Filed as
[PREPIO-197](https://linear.app/qiuyue/issue/PREPIO-197).

Other results:

- **PREPIO-145 confirmed still exposed, this time on the remote.** The shallow clone
  no longer reaches `79c2097`, so this run asked the GitHub API instead. The commit
  still exists with its original SHA, and
  `docs/audits/assets/2026-07-09/11-d-new-interview.png` at that ref is still the
  **146,389-byte** pre-redaction blob. On `HEAD` the same file is the 23,025-byte
  placeholder. No history rewrite has happened. The PII is not reproduced here.
- **Merged code since 2026-11-14 re-checked:** #375, #395, #393, #378, the
  `evals/research` harness, and the test-only PRs. This run agrees with the 2026-12-09
  table. The `research_yield` log adds only the `role_family` enum, so no
  `role`/`userNote` text reaches it. The interview-card date is parsed strictly as
  ISO. The eval harness is offline only and uses no secrets or network. The
  2026-11-05 UX screenshots on `main` were opened and show only synthetic data.
- **Evidence-ledger residuals re-probed.** The fix from #375 holds: for "Acme",
  `acme.attacker.example` is `market_heuristic` / low. But for a multi-word company
  name, any domain whose registrable label equals one of the significant words still
  gets `official_company` / high: `america.xyz` for "Bank of America", `street.io` for
  "Jane Street", `sachs.example` for "Goldman Sachs". This is
  [PREPIO-196](https://linear.app/qiuyue/issue/PREPIO-196) (Backlog), already tracked.
  The trailing-dot case is still fixed only in open PR #408 / #411.
- **`npm audit` rose from 27 to 30** (1 low, 19 moderate, 8 high, 2 critical). With
  `--omit=dev` it rose from 5 to 6 (1 moderate, 5 high). The new entries are `mammoth`
  (high), `parse5` (high, test-only through `jsdom`), and `vite`, which is now rated
  critical (Windows `launch-editor`, dev server only). None of them is reachable in the
  product as it ships. Triage is under Low.
- Secret scan is clean. Every blocking CI gate passes.

## Commands run

- `npm install`: **pass** (SessionStart hook, 748 packages).
- `npm run lint`: **runs, exits 1**: 49 problems (40 errors, 9 warnings). These are
  the same pre-existing classes as before. Lint is informational in CI.
- `npm run typecheck`: **pass at baseline** (app 61, node 0).
- `npm run typecheck:functions`: **pass at baseline** (19 Deno errors). The proxy
  allowed the remote imports in this run.
- `npm run build`: **pass**: 41 precache entries, 1243.85 KiB.
- `npm test`: **pass**: 63 files, 729 tests. The first full run showed one failed
  file. That file was this run's own temporary probe (see below), deleted while the
  suite was running. A clean re-run passed 63 of 63.
- `npm audit` / `npm audit --omit=dev`: 30 / 6. See above.
- Secret scan: `git grep` for OpenAI/Tavily keys, Supabase secret keys, JWTs and
  private keys outside docs. **Clean**. The only tracked env file is `.env.example`,
  and it holds placeholders only.
- GitHub API, read only: commit `79c2097` and the blob size at that ref, the
  Dependabot alerts endpoint, and the list of open PRs. Branch protection could not
  be read (403, "Resource not accessible by integration").
- A temporary vitest probe of `buildEvidenceLedger`, removed afterwards and not
  committed.

## Findings

### Critical

- None. The two `npm audit` criticals (`cross-spawn`, and `vite` through
  `launch-editor`) are Windows-only dev tooling. CI runs on Ubuntu, and neither ships
  in the bundle.

### High

- [ ] **Production CV PII in Git history (PREPIO-145).** Carried over, and re-verified
  on the remote this run.
  - Evidence: `gh api repos/Akkkkkkki/Prepio/contents/docs/audits/assets/2026-07-09/11-d-new-interview.png?ref=79c2097`
    returns a size of **146,389 bytes**. `HEAD` has a 23,025-byte placeholder. Commit
    `79c2097` ([PREPIO-139] #297) still resolves on GitHub with its original SHA.
  - Risk: real personal data is still publicly fetchable by SHA from a public
    repository. This blocks freeze exit.
  - Recommended fix: unchanged. The owner runs the history purge and the coordinated
    force-push described in `docs/FREEZE_RELEASE.md` §1. Never run it unattended.
  - Owner / next step: **PREPIO-145** (Qiuyue, Urgent, Todo, last updated 2026-11-24).
    Together with **PREPIO-168** (credential rotation, Urgent, Todo), this is the
    gating freeze security work.

### Medium

- [ ] **Dependabot alerts are disabled, so no Dependabot security updates can run.**
  New and verified.
  - Evidence: `GET /repos/Akkkkkkki/Prepio/dependabot/alerts` returns HTTP 403 with
    "Dependabot alerts are disabled for this repository". `.github/dependabot.yml:5`
    claims "security updates remain enabled". Every security bump since September came
    from a hand-written PR (#350, #353, #389), never from Dependabot.
  - Risk: the freeze pauses version updates on the assumption that the security
    channel still works. It does not. Today's advisories are not reachable at runtime,
    but a future advisory on a runtime dependency or on the Deno edge imports would
    only be noticed if a person ran `npm audit`.
  - Recommended fix: the owner turns on Dependency graph, Dependabot alerts and
    Dependabot security updates (plus secret scanning and push protection) under
    Settings → Code security. `open-pull-requests-limit: 0` can stay; it does not apply
    to security-update PRs. After that, correct the comment in `dependabot.yml` if it
    is still wrong.
  - Owner / next step: **[PREPIO-197](https://linear.app/qiuyue/issue/PREPIO-197)**
    (filed this run, Quality & Maintenance, Chore + area:infra). This is a repo
    settings change, so it cannot be done from a PR.

- [ ] **Evidence-ledger over-trust residuals (PREPIO-194, PREPIO-196, trailing dot in
  #408).** Carried over and re-probed.
  - Evidence: on `24e3b24`, three multi-word cases return `official_company` / high:
    "Bank of America" + `america.xyz`, "Jane Street" + `street.io`, and "Goldman Sachs"
    + `sachs.example`. The cause is that `companyMatchTargets` treats any single
    significant word as an exact match for the registrable label
    (`evidence-ledger.ts:266`). "Acme" + `acme.attacker.example` is correctly `low`.
  - Risk: content integrity. A cheap domain registration that ranks for the company
    query is weighted as an official source. Users cannot read each other's data
    through this.
  - Recommended fix: as written in PREPIO-196. For multi-word names, require the
    compact form or all significant tokens, and keep an allow-list of known
    single-word employer domains such as `meta.com` for "Meta Platforms". This changes
    trust classification, so it needs owner review and the PREPIO-124 deploy path. A
    hygiene run should not ship it.
  - Owner / next step: PREPIO-196 (Backlog). PREPIO-194 is still marked In Progress,
    but its only PR (#413) was closed. The owner should also decide on #408 / #411.

### Low / clean-up

- [ ] **Advisories that are new this run, none of them reachable at runtime.**
  - `mammoth` ≤1.12.2 (GHSA-fp33-4hh4-xjj5, ReDoS in the style-map tokenizer). Prepio
    only calls `extractRawText` without a style map (`src/lib/resumeUpload.ts:174`),
    so the tokenizer is never reached. The code runs client-side on the user's own
    file, and `FROZEN_PRODUCT.resumeUpload = false` (`src/lib/frozenProduct.ts:8`)
    hides upload anyway.
  - `parse5` 8.0.1 (GHSA-wp8c-jm64-5g84) comes only through `jsdom@29.1.1`, so it is
    test-only.
  - `vite` 7.x is now rated critical (`launch-editor` Windows escaping). That affects
    the dev server only.
  - Recommended fix: fold these into the next owner-approved lockfile refresh,
    together with the 2026-12-09 items (`react-router` 7.18.5, `cross-spawn` ≥7.1.1,
    removing the unused direct `zod`).

- [ ] **Carried from 2026-12-09 and still accurate:** `supabase/.temp/` is tracked
  even though it is gitignored (untrack it after PREPIO-124); the test and baseline
  numbers in `CLAUDE.md` are stale (the fix is already in open PR #420, so it is not
  duplicated here); and `npm audit` is not a CI step. PREPIO-197 makes the last item
  less urgent.

## Small fixes made in this run

- None to source, dependencies or config. The new finding needs a repo settings change
  (PREPIO-197). The ledger residual changes trust classification (PREPIO-196). Both
  are owner decisions.
- Filed **PREPIO-197** in Linear.
- Added this note and its row in `docs/audits/README.md`.

## Deferred items

- **PREPIO-145 / PREPIO-168**: history purge and credential rotation. Owner, Urgent.
- **PREPIO-197**: enable Dependabot alerts and security updates. Owner, settings only.
- **PREPIO-196, PREPIO-194, #408 / #411**: evidence-ledger residuals.
- **Lockfile security refresh**: `react-router` 7.18.5, `cross-spawn`, `mammoth`,
  `vite` patch, and removing the direct `zod`. Put them in #389 or the next approved
  refresh. PREPIO-98 covers the major versions.
- **Untrack `supabase/.temp/`** after PREPIO-124.

## Questions for product owner

- **Can you turn on Dependabot alerts and security updates (PREPIO-197)?** The freeze
  config assumes that channel exists, and it does not.
- **Should hygiene notes keep arriving as PRs?** This was asked on #420 and has not
  been answered. Six audit-note PRs and #389 are still open. This PR can be closed
  without merging; PREPIO-197 holds the only new action.

## Next review focus

1. **PREPIO-197.** Once alerts are on, check the first batch against the triage above.
2. **Freeze gates:** progress on PREPIO-145, PREPIO-168 and PREPIO-124. Merged code is
   not deployed code.
3. **Ledger residuals:** re-probe the multi-word and trailing-dot cases when
   PREPIO-196 or #408 lands.
