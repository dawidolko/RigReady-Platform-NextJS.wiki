# Getting Started

## Prerequisites

- Node.js 24 (`.nvmrc` is `24`, `engines.node` is `>=24.0.0`)
- npm
- For browser tests: Playwright Chromium (`npx playwright install chromium`)

No API keys are needed.

## Clone and install

```bash
git clone https://github.com/dawidolko/RigReady-Platform-NextJS.git
cd RigReady-Platform-NextJS
npm ci
```

## Run and build

```bash
npm run dev     # next dev, http://localhost:3000
npm run build   # next build, then harden-csp.mjs and write-redirects.mjs; output in out/
npm run serve   # serve out/ on http://localhost:3000
```

## Refresh data (optional)

The snapshots in `data/` are committed, so the site builds without calling any API.

```bash
npm run fetch:zbudujkompa
npm run fetch:cheapshark
npm run fetch:steam
npm run fetch:all          # all three, in that order
```

## Checks and tests

```bash
npm run check:secrets
npm run typecheck
npm run lint            # or lint:fix
npm run format          # or format:check
npm run check:lang      # pl.json / en.json parity
npm run test:unit       # node --test tests/unit/*.test.mjs
npm test                # check:lang + test:unit
npm run verify          # secrets, typecheck, lint, format, tests, build, SEO checks (alias: npm run check)
```

Browser suites (need `npm run build && npm run serve` first):

```bash
npm run test:theme
npm run test:a11y
npm run test:layout
npm run test:crawl
npm run test:browser    # all four
npm run test:seo
```

Other:

```bash
npm run lighthouse      # .tools/scripts/lighthouse.mjs
npm run audit           # npm audit --audit-level=high
npm run screenshots     # README screenshots from the built site
npm run brand:assets
```
