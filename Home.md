# RigReady

![RigReady: a picture of the project above a band with its logo, its name and rigready.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/RigReady-Platform-NextJS/images/banner.jpg)

RigReady combines two questions a PC player asks before buying a game: is this a good price, and will it run on my computer. It tracks current deals and all-time lows across stores through CheapShark, reads each game's minimum and recommended requirements from the Steam store, and compares them with your build part by part. When a game will not run well, it suggests the cheapest single part to upgrade, taken from the [ZbudujKompa](https://zbudujkompa.dawidolko.pl) catalogue with its Polish price.

There is no backend and no tracking. Scheduled jobs write JSON snapshots into `data/`, Next.js exports a static site, and the build check, wishlist and region choice run in the browser (`localStorage`).

**Live site:** https://rigready.dawidolko.pl

## Features

- Deal grid where each deal gets a verdict for your build (runs well, runs, below minimum, not enough data), with filters by verdict, store, price and title
- Per-store prices, the all-time low with its date, and a "buy now or wait" hint
- Requirement check for processor, graphics card, memory and disk space, with the Steam text and how it was read
- Upgrade path: the cheapest single ZbudujKompa part that lifts a game by one verdict (a processor stays on your socket)
- Wishlist with target prices, stored in the browser
- Steam prices in PLN, EUR, GBP and USD next to the cheapest store offer in USD
- Build import from a link, for example `/en/my-rig/?cpu=ryzen-5-7600&gpu=rtx-5060&ram=32` (ZbudujKompa part ids)
- Polish at `/`, English at `/en/`, with old Polish paths redirected
- Light and dark themes, WCAG 2.2 AA checks with axe

![The deal grid with verdict-lit cards, light theme](https://raw.githubusercontent.com/dawidolko/RigReady-Platform-NextJS/main/docs/readme/home-desktop-light.webp)

![The build form with processor, graphics, memory and disk](https://raw.githubusercontent.com/dawidolko/RigReady-Platform-NextJS/main/docs/readme/rig-desktop-light.webp)

## Tech stack

- Next.js 16 (static export), React 19, TypeScript 5
- Tailwind CSS 4 (`@tailwindcss/postcss`), design tokens in plain CSS
- Node 24 data jobs in `scripts/fetch/`
- `node:test`, Playwright, `@axe-core/playwright`
- ESLint 9, Prettier 3, `sharp`
- GitHub Actions and GitHub Pages

## Related

- [ZbudujKompa](https://github.com/dawidolko/ZbudujKompa) - source of the parts catalogue

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
