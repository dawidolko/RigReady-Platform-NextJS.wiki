# Architecture

Scheduled jobs fetch deals, requirements and prices and write JSON snapshots into `data/`. Next.js reads them at build time and exports a static site. The verdict and upgrade logic runs in the browser against the visitor's saved build.

Repo docs: [.docs/architecture.md](https://github.com/dawidolko/RigReady-Platform-NextJS/blob/main/.docs/architecture.md), [.docs/data-sources.md](https://github.com/dawidolko/RigReady-Platform-NextJS/blob/main/.docs/data-sources.md).

## Folder structure

```text
.github/workflows/   deploy.yml, data.yml
.tools/scripts/      check-secrets, harden-csp, write-redirects, lighthouse, screenshots, brand assets
data/                deals.json, steam.json, steam-prices.json, zbudujkompa.json (committed)
lang/                pl.json, en.json
public/              CNAME, .nojekyll, icons, a11y panel, llms.txt, credits.json
scripts/fetch/       cheapshark.mjs, steam.mjs, zbudujkompa.mjs, lib.mjs
src/
  app/(pl)/          Polish routes at /
  app/(en)/en/       English routes at /en/
  components/        deals, game, rig, wishlist, hero, layout, pages, state
  lib/
    hardware/        match.ts (requirement text -> scores), tiers.ts
    assemble.ts      joins snapshots into Game records
    verdict.ts       compares scores with the visitor's build
    upgrade.ts       cheapest catalogue part that lifts the verdict
    browser-store.ts localStorage store (useSyncExternalStore)
    legacy-paths.ts  old Polish paths for redirect pages
tests/               unit/, lang, theme, a11y, layout, crawl, seo
```

## Routes

| Polish | English | Page |
| --- | --- | --- |
| `/` | `/en/` | Deal grid |
| `/my-rig/` | `/en/my-rig/` | Build form and link import |
| `/games/<slug>/` | `/en/games/<slug>/` | Prices, hint, requirement check, upgrade |
| `/wishlist/` | `/en/wishlist/` | Wishlist (noindex) |
| `/sources/` | `/en/sources/` | Sources and update times |
| `/support/` | `/en/support/` | Support page |
| `/accessibility/` | `/en/accessibility/` | Accessibility statement |

## Data flow

```mermaid
flowchart LR
  Z[ZbudujKompa repo<br>src/lib/parts/*.ts] --> J[scripts/fetch/*.mjs]
  C[CheapShark API] --> J
  S[Steam store appdetails] --> J
  T[data.yml<br>cron 23 */6 * * *] --> J
  J --> D[data/*.json]
  D -->|commit + gh workflow run| W[deploy.yml]
  W --> B[next build -> out/]
  B --> P[GitHub Pages]
  P --> U[Browser: verdict.ts + upgrade.ts<br>with the saved build]
```

## Jobs

1. `zbudujkompa.mjs` reads the current `main` commit of `dawidolko/ZbudujKompa` via the GitHub API and downloads the part modules (`cpus.ts`, `gpus.ts`, `ram.ts`, `storage.ts`, `pricing.ts`, `prices.ts`) from `raw.githubusercontent.com` at that commit. It skips the work when the commit has not moved.
2. `cheapshark.mjs` reads active stores and up to 96 on-sale games from several deal listings, with each game's offers and cheapest price ever (1.5 s pause between requests).
3. `steam.mjs` reads requirements (cached for 7 days), genres, descriptions and prices in four regions from `store.steampowered.com/api/appdetails` (1.6 s pause between requests).

## How a verdict is made

`src/lib/hardware/match.ts` finds each named part in the Steam requirement text and places it on one relative scale shared with ZbudujKompa's performance scores. Older parts use editorial tiers from `src/lib/hardware/tiers.ts`. Scores within five per cent count as met; vague text falls back to a general class and the verdict is marked as partly checked.

![A game page with its price box and requirement table](https://raw.githubusercontent.com/dawidolko/RigReady-Platform-NextJS/main/docs/readme/game-desktop-dark.webp)
