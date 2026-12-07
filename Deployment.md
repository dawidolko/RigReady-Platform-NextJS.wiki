# Deployment

The site is deployed to GitHub Pages at **https://rigready.dawidolko.pl**. The domain is in both the root [`CNAME`](https://github.com/dawidolko/RigReady-Platform-NextJS/blob/main/CNAME) and [`public/CNAME`](https://github.com/dawidolko/RigReady-Platform-NextJS/blob/main/public/CNAME); the latter is copied into `out/` by the export, and the workflow fails if `out/CNAME` is missing.

## Workflows

### `deploy.yml` - Deploy to GitHub Pages

- **Triggers:** push to `main`, `workflow_dispatch` (also started by `data.yml` after a data commit)
- **Node:** 24
- **Jobs:**
  1. `verify` - `check:secrets`, `typecheck`, `lint`, `format:check`, `npm test`
  2. `browser` - build with `NEXT_PUBLIC_SITE_URL=http://localhost:3000`, serve `out/` on port 3000, run `test:theme`, `test:a11y`, `test:layout`, `test:crawl`, then `npm run audit`
  3. `build` - build with `NEXT_PUBLIC_SITE_URL=https://rigready.dawidolko.pl`, check `out/.nojekyll`, `out/CNAME`, `out/index.html`, `out/en/index.html`, run `test:seo`, upload `./out` as the Pages artifact
  4. `deploy` - `actions/deploy-pages@v4`

### `data.yml` - Refresh data

- **Triggers:** cron `23 */6 * * *` (every six hours at minute 23, UTC), `workflow_dispatch`
- **Steps:**
  - `fetch:zbudujkompa` (allowed to fail; the previous snapshot is kept and a warning is printed)
  - `fetch:cheapshark` - CheapShark API `https://www.cheapshark.com/api/1.0`
  - `fetch:steam` - Steam store `https://store.steampowered.com/api/appdetails`
  - Snapshot shape tests: `node --test tests/unit/snapshot.test.mjs tests/unit/verdict.test.mjs`
  - If `data/` changed: commit as `github-actions[bot]`, `git pull --rebase`, push to `main`, run `gh workflow run deploy.yml --ref main`
- **Permissions:** `contents: write`, `actions: write`

## Environment variables

No secrets are needed; `.env.example` holds no variables.

| Name | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SITE_URL` | Absolute address for canonical links, sitemap and SEO checks |
| `NEXT_PUBLIC_BUILT_AT` | Build clock that price ages are judged against; defaults to the build time in `next.config.ts` |
| `TEST_BASE_URL` | Base URL for the browser suites |
| `GH_TOKEN` | Workflow token used by `data.yml` to dispatch the deploy |

## Post-build steps

- `.tools/scripts/harden-csp.mjs` hardens the Content-Security-Policy in the exported HTML.
- `.tools/scripts/write-redirects.mjs` writes small meta-refresh pages for the old Polish paths, because GitHub Pages cannot send redirect headers.
