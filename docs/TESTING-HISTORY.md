# Testing history: mom-app

Last updated 17 Dec 2026.

Repository: FChecklist/mom-app (MOM v2, default branch `main`, not archived). Repo HEAD when this file was written: `a4cfe0ba514c1affe0bf3fcfdd1c22eb508036c1`.

## 1. Scope and sources

- **Window:** 18 Oct 2026 to 17 Dec 2026. GitHub run times are UTC and were filtered by their UTC date.
- **Master note:** https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md (this repo is in section 14, "Other repositories").
- **Registry:** `C:/ct/ops-reg-testing/tests.csv`, line 142 (the only registry row for this repo, dated 25 Nov 2026).
- **CI source:** GitHub Actions run list collected 17 Dec 2026 (4 runs fetched, all 4 in window).
- **Repo test commands:** `bun test` (from `package.json` and `README.md`), plus the CI steps in `.github/workflows/test.yml`. Section 7 lists them.

## 2. Dated test and check runs

Counts are workflow runs, not test cases. Test case counts are `unverified`.

| Date (UTC) | Layer | What | Count or result | Commit | Source |
|---|---|---|---|---|---|
| 2026-11-25 11:59 | integration, browser/UI (DOM-level), typecheck | "tests" workflow (`test.yml`), latest run, branch `p1/mark-139-2026-11-25`. Runs `bun run typecheck` and `bun run test` | success. In window: 4 of 4 passed | 7189ce08778c0817114cfa98b64e7350dc4af0be | https://github.com/FChecklist/mom-app/actions/runs/45609535731 ; `tests.csv` line 142 |

What the suite covers, per `README.md`: server tests on in-memory SQLite, and DOM-level UI tests that run the real `public/app.js` against the real API with a fake network. Test case counts: `unverified`.

Layers not recorded for this repo in the window (unit as a separate layer, e2e, API as a separate layer, security, performance, independent audit, live smoke check): none in the sources.

## 3. CI run counts per workflow (in window)

| Workflow (file) | Runs in window | success | failure | cancelled or skipped | Oldest to newest (UTC) |
|---|---|---|---|---|---|
| tests (`test.yml`) | 4 | 4 | 0 | 0 | 2026-11-17 to 2026-11-25 |
| **Total** | **4** | **4** | **0** | **0** | |

## 4. Latest run per workflow

| Workflow | Date and time (UTC) | Branch | Commit | Result | Run URL |
|---|---|---|---|---|---|
| tests | 2026-11-25 11:59 | p1/mark-139-2026-11-25 | 7189ce08778c0817114cfa98b64e7350dc4af0be | success | https://github.com/FChecklist/mom-app/actions/runs/45609535731 |

## 5. Known failures and flaky results

- **Known failures in window:** none. 4 of 4 runs passed.
- **Flaky results:** none recorded in the sources. GitHub re-run history is not exposed by the run list, so reruns are not counted.
- **Owner-named failures (master note section 15):** none for this repo.

## 6. Gaps and open owner steps

- **Only four CI runs in window, all on one branch, 17 to 25 Nov 2026.** No run is recorded after 25 Nov 2026 for this repo.
- **Payments are not connected yet.** The README (deploy step 3 and the payments checklist) says this site must first be registered in the central payment ledger before checkout works. No payment test for this repo is recorded in the window. The master note's open real-money tests (section 19, M1) are not named against this repo.
- **Deployment not recorded.** The README deploy steps (D1 migrations on remote, Pages deploy) have no run record in the window. The README says the migrations were applied to a local D1 database; that date is `unverified`.
- **Public-launch protections not tested.** The README recommends Turnstile or a WAF rule in front of the sign-in and share-code routes. No test or record exists for this.
- **Security.** No SAST, DAST or pen-test record exists for this repo in the window. CodeQL is recorded only for `veda-advisors`.
- **Performance.** No performance or load record exists for this repo in the window.
- **Owner steps (master note section 19):** none of T1 to T5, M1 to M7, A1, A2 or A6 names this repo.

## 7. How to run each suite

From the repo root, with Bun installed (commands from `README.md` and `package.json`):

- **All tests:** `bun test` (also run by `test.yml` as `bun run test`).
- **Type check:** `bun run typecheck` (`tsc --noEmit`). On a small machine, the README suggests `NODE_OPTIONS=--max-old-space-size=1536` first.
- **Local app with a demo team:** `bun run dev -- --seed`, then open http://localhost:8788. Sign-in uses a demo e-mail; the 6-digit code shows on screen in dev mode.
- **Build (not a test):** `bun run build`.
- **Local database migrations (not a test):** `bun run db:local`.
- **Demo data (not a test):** `bun run seed`.
- **CI order (`test.yml`):** `bun install --frozen-lockfile`, then `bun run typecheck`, then `bun run test`.

## 8. Links

- Master note: https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md
- Registry row: `C:/ct/ops-reg-testing/tests.csv`, line 142.
