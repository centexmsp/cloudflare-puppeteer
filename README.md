# Cloudflare Browser Run

## Consolidation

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
