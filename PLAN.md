# PLAN: cloudflare-puppeteer

| Field | Value |
|---|---|
| Repo | centexmsp/cloudflare-puppeteer |
| Checkout | ~/cloudflare-puppeteer (only checkout; no worktrees, no lane folders) |
| Default branch | main |
| Owner | in81 |
| Lifecycle | active |
| Last reviewed | 2026-12-30 |
| Hub catalog row | [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `cloudflare-puppeteer` |
| Consolidation plan | ~/REPO-CONSOLIDATION-PLAN-2026-12-01-r3.md |
| Consolidation status | ~/backups/r3/STATUS-r3.md |

## 1. Purpose
Puppeteer Core fork that works with Cloudflare Browser Workers. See [README.md](README.md).

## 2. Standards and rules that apply
- Hub SSOT: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/STANDARDS_SSOT.md) (L1), [CONSUMER_SSOT_BACKLINK_MINIMUM.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/CONSUMER_SSOT_BACKLINK_MINIMUM.md) (L2)
- One checkout: [REPO_HOME_ONE_CHECKOUT_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/REPO_HOME_ONE_CHECKOUT_SSOT.md) (L3)
- Plan and README format: [PROJECT_PLAN_FILE_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/PROJECT_PLAN_FILE_SSOT.md), [README_STANDARD_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/README_STANDARD_SSOT.md)
- Repo-type standards: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/STANDARDS_SSOT.md#1-code-quality-standards) (code quality); [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/STANDARDS_SSOT.md#2-security-standards) (security); [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/STANDARDS_SSOT.md#4-testing-standards) (testing); [LOCAL_PR_MERGE_EVIDENCE_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/LOCAL_PR_MERGE_EVIDENCE_SSOT.md#1-freeze-holds-local-merge-freeze-hold-1) (1. Freeze holds (LOCAL-MERGE-FREEZE-HOLD-1))
- Rules: [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md) (L4): [RUL-S04](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-s04) (owner yes for merges, deletes, deploys); [RUL-S10](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-s10) and [RUL-C100](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-c100) (secrets); [RUL-C89](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-c89) (disk floors)
- Docs: [README.md](README.md), [AGENTS.md](AGENTS.md), [LICENSE](LICENSE). `CHANGELOG.md`, `wiki/ROADMAP.md`, `wiki/HANDOFF.md`, and `SECURITY.md` are absent.

## 3. Current status
- 2026-12-30: this pull request adds PLAN.md and the README standard sections.
- Main head before this plan: `824ef5fc`. After this pull request merges, `~/cloudflare-puppeteer` on main carries this file.
- Version / last release: `@cloudflare/puppeteer` package version `3.0.0`. `@cloudflare/playwright` package version `1.5.0`. `@cloudflare/playwright-mcp` package version `0.0.6`.
- CI: `.github/workflows` holds the fork test, smoke, lockfile, and publish workflows. Hosted checks on this fork are active. Program hosted Actions stay frozen. Local merge evidence applies.
- Open PRs: this PLAN.md and README pull request adds these files.
- 2026-12-30 GitHub read: no open pull request. Latest merged pull is #4 at `824ef5fc`.
- 2026-12-30: the GitHub-read bullet was taken before this pull request was opened. This PLAN.md and README pull is the current docs update.
- Local-only work on the M5: 0 commits on no remote, 0 stashes.
- Untracked `.cursor/hooks/logs/policy-events.jsonl` stays on disk. Pull #4 ignores `.cursor/hooks/logs/`.
- This repo is a fork of `cloudflare/browser-run`. GitHub `isFork` is true. Parent is `cloudflare/browser-run`. The upstream remote is `https://github.com/cloudflare/puppeteer.git`. After pull #3, origin/main is 9 commits ahead of upstream/main `671fac9a` and 0 behind.
- Documented `git submodule update --init` succeeded on 2026-12-30. Log: `~/backups/r3/p24-puppeteer-submodule.txt`.
- Documented `npm ci` succeeded on 2026-12-30 with Node 22.24.0. Log: `~/backups/r3/p24-puppeteer-npm-ci.txt`.
- Documented `npm run build` succeeded on 2026-12-30 with Node 22.24.0. Log: `~/backups/r3/p24-puppeteer-build.txt`.
- Live `wrangler` deploy was not run in this docs pull.
- Submodules: `submodules/jest` at `b3b4a09e`, `submodules/playwright` at `be480cb5`, `submodules/playwright-mcp` at `c5a2324a`, `submodules/puppeteer` at `b21c17e3`.
- LICENSE is Apache-2.0. GitHub license is Apache-2.0. Root `package.json` and the published packages `@cloudflare/puppeteer`, `@cloudflare/playwright`, and `@cloudflare/playwright-mcp` declare Apache-2.0. The test and example manifests `packages/puppeteer-cloudflare/tests/package.json`, `packages/playwright-cloudflare/tests/package.json`, `packages/playwright-cloudflare/examples/todomvc/package.json`, and `packages/playwright-cloudflare/examples/stagehand/package.json` declare ISC. `packages/browser-test-runtime/package.json` has no license field.
- 2026-12-30 10:25 PM CT: pull #5 merged at `72a8290b`. PLAN.md and the README standard sections are on main. Checkout `~/cloudflare-puppeteer` equals GitHub main. cloudflare-puppeteer-W2 is done.
- 2026-12-30 10:25 PM CT: this STEP DOCS pull request records pull #5. The earlier line that calls the PLAN.md and README pull current is retained history.
- 2026-12-30 10:25 PM CT: the GitHub-read bullet that named #4 as the latest merged pull is retained history. Latest merged pull is #5 at `72a8290b`.
- 2026-12-30 10:25 PM CT: the Open PRs bullet that called the PLAN.md and README pull the current docs update is retained history. Pull #5 merged. This STEP DOCS pull is the current docs update.
- 2026-12-30 10:31 PM CT: pull #6 merged at `107a36b8`. STEP DOCS is on main. Checkout `~/cloudflare-puppeteer` equals GitHub main. The earlier line that calls the STEP DOCS pull request current is retained history.
- 2026-12-30 10:31 PM CT: the bullet that named #5 as the latest merged pull is retained history. Latest merged pull is #6 at `107a36b8`.
- 2026-12-30 10:31 PM CT: the bullet that called the STEP DOCS pull the current docs update is retained history. Pull #6 merged. This follow-up docs pull is the current docs update.

## 4. Work orders (current)
ID format cloudflare-puppeteer-Wn. Priority P1-P5 ([STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/STANDARDS_SSOT.md#13-work-ordering-standard-mandatory--2026-10-21) section 13). At most one is in progress.

| ID | Priority | Title | State (queued / in progress / review / done) | Acceptance (testable) | Branch / PR | Blocked on |
|---|---|---|---|---|---|---|
| cloudflare-puppeteer-W2 | P2 | Add PLAN.md (this file) and bring README to the 2026 template | review | PLAN.md and the README standard sections are on main | r3/m5/docs-p24-cloudflare-puppeteer-plan | none |
| cloudflare-puppeteer-W1 | P1 | Keep one checkout ~/cloudflare-puppeteer, current on main | queued | git status clean on main, 0 stashes, 0 commits off remote, no other checkout of this repo on disk | none | cloudflare-puppeteer-W2 |

The first work-order table in this section is retained history from the PLAN.md pull. The current work order is the later table in this section.

Current work order after pull #5:

| ID | Priority | Title | State (queued / in progress / review / done) | Acceptance (testable) | Branch / PR | Blocked on |
|---|---|---|---|---|---|---|
| cloudflare-puppeteer-W2 | P2 | Add PLAN.md (this file) and bring README to the 2026 template | done | PLAN.md and the README standard sections are on main `72a8290b` | merged #5 | none |
| cloudflare-puppeteer-W1 | P1 | Keep one checkout ~/cloudflare-puppeteer, current on main | queued | git status clean on main, 0 stashes, 0 commits off remote, no other checkout of this repo on disk | none | none |

## 5. Pending work (queue, ordered)
| Pos | ID | Priority | Title | Why now / depends on |
|---|---|---|---|---|
| 1 | cloudflare-puppeteer-W2 | P2 | Add PLAN.md (this file) and bring README to the 2026 template | this pull request |
| 2 | cloudflare-puppeteer-W1 | P1 | Keep one checkout ~/cloudflare-puppeteer, current on main | cloudflare-puppeteer-W2 |
| 3 | cloudflare-puppeteer-W3 | P3 | Live wrangler deploy stays HITL | in81 |

The first pending-work table in this section is retained history from the PLAN.md pull. The current pending work is the later table in this section.

Current pending work after pull #5, lower priority number first:

| Pos | ID | Priority | Title | Why now / depends on |
|---|---|---|---|---|
| 1 | cloudflare-puppeteer-W1 | P1 | Keep one checkout ~/cloudflare-puppeteer, current on main | W2 is done |
| 2 | cloudflare-puppeteer-W3 | P3 | Live wrangler deploy stays HITL | in81 |

## 6. Decisions and risks
- Parallel lanes are retired (one checkout, one task at a time).
- 2026-12-30: lifecycle is recorded as active because the GitHub repo is not archived and the survivor checkout is in use. Purpose is taken from the GitHub description. License is Apache-2.0 from the LICENSE file and GitHub.
- no worktrees, no lane folders (phase 24)
- Live `wrangler` deploy stays HITL. This docs pull does not deploy.
- Same-repo pull requests skip remote Worker deploys when `CLOUDFLARE_API_TOKEN` is empty.

## 7. Cross-references (keep two-way)
- Hub catalog: [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `cloudflare-puppeteer`
- Wiki: `wiki/ROADMAP.md` and `wiki/HANDOFF.md` are absent.
- Related repos: `cloudflare-playwright` is the sibling Cloudflare browser fork. `cloudflare-browser-isolation` is the Browser Isolation Worker.
- Rules: [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md)
- Renames: none recorded. Upstream parent is `cloudflare/browser-run`. GitHub previously named the parent `cloudflare/puppeteer`.

## 8. Change log of this plan
- 2026-12-30: created from live repository facts in branch `r3/m5/docs-p24-cloudflare-puppeteer-plan`.
- 2026-12-30 10:25 PM CT: consolidation phase 24: merged #5; removed none; worktrees left: none. PLAN.md is on main `72a8290b`.
- 2026-12-30 10:31 PM CT: consolidation phase 24: merged #5 and #6; removed none; worktrees left: none. Main is `107a36b8`.

Consolidation links: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/STANDARDS_SSOT.md) (L1), [REPO_HOME_ONE_CHECKOUT_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/REPO_HOME_ONE_CHECKOUT_SSOT.md) (L3), [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md) (L4), catalog row [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `cloudflare-puppeteer`.
