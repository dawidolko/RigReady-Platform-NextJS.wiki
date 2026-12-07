# FAQ

### Do I need API keys?
No. CheapShark, the Steam store endpoints and the ZbudujKompa repository are all public. `.env.example` has no variables.

### How fresh are the deals?
`data.yml` runs at cron `23 */6 * * *`, every six hours. A deploy only follows when something in `data/` changed. Steam requirements are cached for seven days.

### Can I build the site offline?
Yes. The snapshots in `data/` are committed, so `npm run build` reads them without network calls. Only the `fetch:*` scripts call external services.

### Which Node version?
Node 24 (`.nvmrc` and `engines.node >=24.0.0`). The ZbudujKompa job loads TypeScript modules with Node's built-in type stripping.

### Is the ZbudujKompa catalogue pinned to a fixed commit?
The README says "at a pinned commit", but `scripts/fetch/zbudujkompa.mjs` follows the current `main` commit and records its SHA in `data/zbudujkompa.json`. It only re-downloads when that commit changes.

### The browser tests fail with connection errors.
`test:theme`, `test:a11y`, `test:layout` and `test:crawl` need the built site served: `npm run build && npm run serve`, or set `TEST_BASE_URL`.

### Why do verdicts sometimes say "partly checked"?
Vague requirement text such as "dual core" or "integrated graphics" falls back to a general class. Older parts are placed on approximate editorial tiers (`src/lib/hardware/tiers.ts`), not benchmark results.

### Where is my build saved?
In the browser's `localStorage` (`rigready:build`, `rigready:region`, `rigready:wishlist`, `rigready:theme`). Nothing is sent to a server.

### Why are store prices in dollars?
CheapShark returns prices in USD. Steam prices are shown separately in PLN, EUR, GBP and USD.
