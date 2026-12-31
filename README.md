# Cloudflare Browser Run

## Consolidation

Phase 24 on the M5, 2026-12-30. This pull request adds `PLAN.md` and the README standard sections. Checkout is `~/cloudflare-puppeteer`. Main before this branch is `824ef5fc`. Pull #4 ignored `.cursor/hooks/logs/`. That path stays on disk. Consolidation links: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/STANDARDS_SSOT.md) (L1), [REPO_HOME_ONE_CHECKOUT_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/REPO_HOME_ONE_CHECKOUT_SSOT.md) (L3), [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md) (L4), catalog row [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `cloudflare-puppeteer`. Plan: [PLAN.md](PLAN.md). The Phase 17 and Phase 16 sentences that say `PLAN.md` is still absent are retained history.

Phase 24 on the M5, 2026-12-30 10:25 PM CT. consolidation phase 24: merged #4 and #5; removed none; worktrees left: none. Main is `72a8290b`. `PLAN.md` is on main. This STEP DOCS pull records that merge. The earlier Phase 24 paragraph that says this pull request adds `PLAN.md` is retained history from the PLAN.md pull.

Phase 24 on the M5, 2026-12-30 10:31 PM CT. consolidation phase 24: merged #4, #5, and #6; removed none; worktrees left: none. Main is `107a36b8`. `PLAN.md` is on main. The 10:25 PM CT paragraph that says this STEP DOCS pull records the pull #5 merge is retained history. This follow-up docs pull records pull #6.

Phase 17 on the M5, 2026-12-25 2:22 AM CT. Survivor moved from `~/developer/cloudflare-puppeteer` to `~/cloudflare-puppeteer`. Main is `d8c9b1a0`. One checkout, no worktrees (L1, L3, L4). This repo is a vendor fork. The osint checkout stays. `PLAN.md`, `CHANGELOG.md`, `wiki/HANDOFF.md`, and `wiki/ROADMAP.md` are still absent. Plan: `~/REPO-CONSOLIDATION-PLAN-2026-12-01-r3.md`. Status: `~/backups/r3/STATUS-r3.md`.

Phase 16 on the M5, 2026-12-21 11:14 AM CT. Survivor is `~/developer/cloudflare-puppeteer` on main `ffa32149`. One checkout, no worktrees (L1, L3, L4). This repo is a vendor fork. Main has no product patch beyond the upstream tree. The osint checkout stayed at `ffa32149`. `PLAN.md`, `CHANGELOG.md`, `wiki/HANDOFF.md`, and `wiki/ROADMAP.md` are still absent. Plan: `~/REPO-CONSOLIDATION-PLAN-2026-12-01-r3.md`. Status: `~/backups/r3/STATUS-r3.md`.

This monorepo contains Cloudflare's browser automation libraries for [Browser Run](https://developers.cloudflare.com/browser-run/).

## Packages

| Package                                                              | Description                                                  |
| -------------------------------------------------------------------- | ------------------------------------------------------------ |
| [`@cloudflare/puppeteer`](./packages/puppeteer-cloudflare)           | Puppeteer port for Cloudflare Workers and Browser Run        |
| [`@cloudflare/playwright`](./packages/playwright-cloudflare)         | Playwright port for Cloudflare Workers and Browser Run       |
| [`@cloudflare/playwright-mcp`](./packages/playwright-mcp-cloudflare) | Playwright MCP server for Cloudflare Workers and Browser Run |

See [RELEASING.md](./RELEASING.md) for the package release process.

## Setup

```shell
git submodule update --init
npm ci
npm run build
```

## Upstream Patches

The ports use upstream repositories as Git submodules. Cloudflare-specific changes live in patches under [`patches/`](./patches).

Apply all patches:

```shell
npm run patch
```

Regenerate them after changing the submodules:

```shell
npm run diff
```

## Route selected browser requests through your Worker

Browser Run RPC bindings accept an `outboundByHost` map. Each value is a Worker
Fetcher created by the caller. Browser Run sends requests for that hostname to
the Fetcher, so the request can use the caller's authentication or private
network access.

```ts
const browser = await puppeteer.launch(env.MYBROWSER, {
  outboundByHost: {
    'app.example.com': ctx.exports.MyApp({props: {}}),
  },
});
```

Create the Fetcher and launch the browser in the same Worker invocation. The
map carries live Worker capabilities and is not supported by URL endpoints or
legacy HTTP-only bindings.

More information in the [developer docs](https://developers.cloudflare.com/browser-rendering/).

## License

Apache-2.0

## Status
Lifecycle active. `@cloudflare/puppeteer` package version `3.0.0`. Plan, work orders, and pending work: [PLAN.md](PLAN.md).

## Quickstart
Documented commands from the retained Setup section succeeded on 2026-12-30 with Node 22.24.0.

```bash
git clone git@github.com:centexmsp/cloudflare-puppeteer.git ~/cloudflare-puppeteer
cd ~/cloudflare-puppeteer
git submodule update --init
npm ci
npm run build
```

Prerequisites: Node 22 for this recorded build. See hub DEVELOPMENT_STACK_AND_VENDOR_VERSIONS_SSOT.md.

## Layout
| Path | What lives there |
|---|---|
| packages/puppeteer-cloudflare/ | Puppeteer port for Cloudflare Workers and Browser Run |
| packages/playwright-cloudflare/ | Playwright port for Cloudflare Workers and Browser Run |
| packages/playwright-mcp-cloudflare/ | Playwright MCP server for Cloudflare Workers and Browser Run |
| patches/ | Cloudflare-specific patches applied to the upstream submodules |
| submodules/ | Upstream jest, playwright, playwright-mcp, and puppeteer trees |
| LICENSE | Apache License 2.0 |
| PLAN.md | plan, work orders, pending work |

## Configuration
Configuration names live in `packages/puppeteer-cloudflare/tests/wrangler.toml`, `packages/playwright-cloudflare/tests/wrangler.toml`, `packages/playwright-cloudflare/examples/todomvc/wrangler.toml`, `packages/playwright-cloudflare/examples/stagehand/wrangler.jsonc`, `packages/playwright-mcp-cloudflare/tests/wrangler.jsonc`, `packages/browser-test-runtime/assets-worker/wrangler.toml`, and `examples/playwright-mcp-cloudflare/wrangler.toml`. Binding names include `BROWSER` and `MYBROWSER`. Secret names used by the fork workflows include `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, `BROWSER_BINDINGS`, `CF_ACCESS_CLIENT_ID`, and `CF_ACCESS_CLIENT_SECRET`. Secrets: 1Password CLI per [RUL-S10](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-s10) and [RUL-C100](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-c100); never in argv or env of staff tools.

## Testing
Documented commands: `git submodule update --init`, `npm ci`, and `npm run build`. Those three commands succeeded on 2026-12-30 with Node 22.24.0. Coverage target: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/STANDARDS_SSOT.md#4-testing-standards) section 4. Hosted checks on this fork are active. Program hosted Actions stay frozen; local merge evidence applies.

## Security
`SECURITY.md` is absent. Secret handling follows [RUL-S10](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-s10) and [RUL-C100](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-c100). Live `wrangler` deploy stays HITL.

## Contributing
One checkout at `~/cloudflare-puppeteer`; no worktrees; one task at a time. Branch from `main`, open a small pull request, and wait for review.

## Standards and rules
- Program SSOT: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/STANDARDS_SSOT.md), [CONSUMER_SSOT_BACKLINK_MINIMUM.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/CONSUMER_SSOT_BACKLINK_MINIMUM.md)
- One checkout: [REPO_HOME_ONE_CHECKOUT_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/REPO_HOME_ONE_CHECKOUT_SSOT.md)
- Plan and README format: [PROJECT_PLAN_FILE_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/PROJECT_PLAN_FILE_SSOT.md), [README_STANDARD_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/README_STANDARD_SSOT.md)
- Rules that bind this repo: [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md): [RUL-S04](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-s04), [RUL-S10](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-s10), [RUL-C100](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-c100), [RUL-C89](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-c89)
- Hub catalog row: [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/f0ebfaad69bd227aef20b615ea6bbfe6eacde11b/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `cloudflare-puppeteer`

## Related repositories
`cloudflare-playwright` is the sibling Cloudflare browser fork. `cloudflare-browser-isolation` is the Browser Isolation Worker.

## License
Apache-2.0. The `LICENSE` file is Apache License 2.0. GitHub license is Apache-2.0. Root `package.json` and the published packages `@cloudflare/puppeteer`, `@cloudflare/playwright`, and `@cloudflare/playwright-mcp` declare Apache-2.0. The test and example manifests `packages/puppeteer-cloudflare/tests/package.json`, `packages/playwright-cloudflare/tests/package.json`, `packages/playwright-cloudflare/examples/todomvc/package.json`, and `packages/playwright-cloudflare/examples/stagehand/package.json` declare ISC. `packages/browser-test-runtime/package.json` has no license field.

## Maintainers
in81 (owner).

## Docs-lint checklist
- [x] Purpose line, status, and quickstart (`git submodule update --init`, `npm ci`, and `npm run build` succeeded on 2026-12-30)
- [x] Layout table, config names only, testing, security, contributing
- [x] Standards and rules block with links
- [x] PLAN.md exists and is linked
- [ ] Related repos link back. `cloudflare-playwright` already records `cloudflare-puppeteer` in README.md and PLAN.md. `cloudflare-browser-isolation` does not yet record this consumer.
- [x] No secrets
