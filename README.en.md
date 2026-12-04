<p align="center">
  <h1 align="center">Horang</h1>
  <p align="center">An offline-first full-trip companion web application for international travelers in Korea</p>
  <p align="center"><a href="README.md">한국어</a> | <strong>English</strong> | <a href="https://horang.seungwoo7050.workers.dev">horang.seungwoo7050.workers.dev</a></p>
  <p align="center">Next.js 16 (Static Export) | React 19 | TypeScript | Zod | date-fns | nuqs | es-toolkit | Service Worker | Cloudflare Workers | Playwright</p>
</p>

## Preview

<p align="center"><img src="assets/screenshots/screens-dark.png" alt="Dark mode preview: 8-flow home, Seoul Station step-free SVG map, bus and taxi guide, and Korean staff card" width="880"></p>

<details>
<summary>Show Light Mode Preview</summary>
<p align="center"><img src="assets/screenshots/screens-light.png" alt="Light mode preview: 8-flow home, Seoul Station step-free SVG map, bus and taxi guide, and Korean staff card" width="880"></p>
</details>

## Overview

From your first hour landing at Incheon Airport and riding AREX to Seoul Station, to navigating Hongik Univ., Myeong-dong, Gangnam, and Seongsu, riding cashless city buses and taxis, ordering at restaurant kiosks with allergy and vegan Korean cards, and handling pharmacies, lost items, City Airport Terminal check-in, and tax refunds. Available in 7 languages (`English`, `日本語`, `简体中文`, `繁體中文`, `Français`, `Español`, `Română`).

> Unofficial travel helper. Not operated by or affiliated with any rail company (AREX, Korail, Seoul Metro) or Incheon International Airport.

## Features

| Screen | Helps with |
| --- | --- |
| **I'm stuck at the gate** | Pick the cause (low balance, error beep, wrong direction, Express ticket), follow the fix step by step, or show staff a Korean card |
| **Which card?** | Choose between a single-journey card, T-money, or the Climate Card based on your current location and trip length |
| **AREX: Express or All-stop?** | Compare travel time and fares side by side, check the next trains from the official timetable, and switch to departure-day mode |
| **Seoul & Hub Stations: exits & transfers** | Step-free elevator routes for heavy luggage and strollers at Seoul Station, Hongik Univ., Myeong-dong, Gangnam, and Seongsu, drawn floor by floor |
| **City bus & taxi guide** | Front-door boarding and rear-door tap-out rules, 30-minute transfer discounts, cashless bus notices, and full-screen taxi driver cards |
| **Dining, kiosks & dietary cards** | Kiosk `010` phone prompt bypass, foreign IC card tips, and Korean allergy, halal, and strict vegan cards (including broth and salted seafood warnings) |
| **Pharmacy, lost item & departure** | Symptom cards for pharmacies (`약`), 119 interpretation and Police Minwon24 (`minwon24.police.go.kr`) lost-item links, T-Locker/T-Luggage, Seoul Station B2 City Airport Terminal, and Tax Refund |
| **Show this to staff** | Short Korean sentences in large type, a full-screen "Show big" view, and direct dialing to the 1330 Korea Travel Helpline |

- **Offline support**: Precaches 368 static assets including timetables and floor-by-floor station maps via Service Worker after the first visit.
- **Static & private**: Runs without sign-up, accounts, a backend, or analytics tracking.
- **Source grading**: Each claim is graded A (verified on site), B (official source), or C (traveler reports) with its last-checked date.
- Tested across light and dark modes, Reduced Motion, forced colors, and screen readers.

## Architecture

```mermaid
flowchart LR
    Content["Content & Domain Data<br/>claims(58), phrases(34), timetables(26x2)<br/>links(7), 5 Hub Graphs, 7 Locales"] --> Guard["Validation Gates<br/>Zod prebuild (Claim.superRefine)<br/>Vitest validateStation, TS AST i18n"]
    Guard --> Build["Static Build & Postbuild<br/>Next.js Static Export (out/)<br/>layoutRoute SVG Precompute<br/>368-Asset SW + 67 Route SHA-256 CSP"]
    Build --> Deploy["CI E2E & Immutable Deploy<br/>serve-out.mjs Offline E2E<br/>Deploy Exact out/ to Cloudflare Workers"]
    Deploy --> Runtime["Offline Runtime<br/>Browser <-> sw.js (canonicalPath)<br/><-> Cache Storage (horang-hash)"]
    Audit["Weekly Drift Audit<br/>sources.yml / check-sources.mts<br/>(Upstream Diff & Report)"] -. "Read-only audit" .-> Content
```

## Key Technical Decisions

### 1. Zero-Backend Offline Delivery, `canonicalPath` Cache-Key Alignment & Per-Route SHA-256 CSP

- **Problem**: Underground rail platforms and pre-roaming arrivals require instant offline rendering, so Horang ships as a static export (`output: "export"`). Static hosting cannot issue per-request CSP nonces, first live deploy hit 13 HTTP 307 redirects (`$` vs `%24` on Next.js RSC files and `/404.html`), and early offline E2E passed even with an empty precache because `context.setOffline(true)` did not block Service Worker fetches.
- **Solution**: [`scripts/postbuild-lib.mts`](scripts/postbuild-lib.mts) hashes 368 static assets into a content-addressed Service Worker ([`scripts/sw.template.js`](scripts/sw.template.js)), normalizes URL segments via `canonicalPath` (`$` -> `%24` with `URIError` protection), and hashes every inline `<script>` to emit 67 per-route CSP blocks in `out/_headers` (enforcing Cloudflare's 100-rule / 2000-char limits) plus `<meta>` CSP on `404.html`. [`scripts/serve-out.mjs`](scripts/serve-out.mjs) emulates Cloudflare 307 redirects locally, and [`.github/workflows/ci.yml`](.github/workflows/ci.yml) deploys the exact E2E-verified `out/` artifact without rebuilding.
- **Verification**: [`e2e/offline.spec.ts`](e2e/offline.spec.ts) enables `PW_EXPERIMENTAL_SERVICE_WORKER_NETWORK_EVENTS=1` and asserts `blockedFromWorker > 0` across 7-locale routes, slashless `/ja`, and malformed percent-encoding. Verified with [`e2e/csp.spec.ts`](e2e/csp.spec.ts) and [`scripts/postbuild.test.ts`](scripts/postbuild.test.ts).

### 2. Evidence-Graded Content Pipeline, 7-Locale Word-Boundary Numeric Sync & Weekly Drift Audit

- **Problem**: Mismatched fares or train times across 7 languages strand travelers on site, while full-HTML hash monitors suffer constant false alarms from unrelated page banners.
- **Solution**: 58 source-graded facts ([`src/content/claims.json`](src/content/claims.json)), 34 Korean communication cards ([`src/content/phrases.json`](src/content/phrases.json)), 26x2 AREX Express timetables, and 7 registered links are decoupled from UI code. [`src/content/schema.ts`](src/content/schema.ts) (`Claim.superRefine` + negative lookaround `hasNumber()`, run at `prebuild` via [`scripts/check-content.mts`](scripts/check-content.mts)) verifies every numeric value in `claim.data` appears accurately in all 7 localized texts, preventing substring false matches (`5,000` inside `15,000`, `3` inside `43`). Staleness emits warnings without blocking urgent deploys, and a dependency-free Node 22 weekly workflow ([`.github/workflows/sources.yml`](.github/workflows/sources.yml), [`scripts/check-sources.mts`](scripts/check-sources.mts)) checks official upstream pages while preserving [`scripts/sources-baseline.json`](scripts/sources-baseline.json) for unreachable sites. *(Note: `verifyClaimWithCiteguard` in `scripts/sources-lib.mts` is an optional standalone helper, not wired into `check-sources.mts` or CI.)*
- **Verification**: [`src/content/schema.test.ts`](src/content/schema.test.ts), [`scripts/sources.test.ts`](scripts/sources.test.ts), [`scripts/timetable.test.ts`](scripts/timetable.test.ts), and [`src/content/links.test.tsx`](src/content/links.test.tsx).

### 3. Deterministic Station Elevator Graph Engine (`src/station-map/`), Build-Time SVG Layout & URL Flow State

- **Problem**: External map APIs fail offline, client-side SVG `getTotalLength()` causes mount jank, and React `useState` wizards break mobile back-navigation and double-tap step control.
- **Solution**: 5 major hubs (Seoul Station, Hongik Univ., Myeong-dong, Gangnam, Seongsu; 8 routes across `3F` to `B7`) are modeled as typed orthogonal graphs (`walk`, `gate`, `elevator`). [`src/station-map/graph.ts`](src/station-map/graph.ts) enforces structural invariants and `claims`/`phrases` referential integrity via `validateStation` (verified in Vitest during `verify:fast` / CI `check`), while Server Component [`src/app/[lang]/station/page.tsx`](src/app/[lang]/station/page.tsx) runs `layoutRoute` at build time to precompute floor-skip spacing and normalized `stepEnds` SVG coordinates with zero runtime pathfinding. [`src/components/useFlowHistory.ts`](src/components/useFlowHistory.ts) backs wizard state with `location.search` (`useSyncExternalStore`), tracks `history.state` depth for clean deep-link back navigation, and guards rapid double-taps (300ms / 24px).
- **Verification**: [`src/station-map/graph.test.ts`](src/station-map/graph.test.ts), [`src/components/useFlowHistory.test.ts`](src/components/useFlowHistory.test.ts), and [`e2e/flow-steps.spec.ts`](e2e/flow-steps.spec.ts).

### 4. Additional Craft & Quality Gates

- **TypeScript AST Hardcoded-Text Guard**: [`src/i18n/i18n.test.ts`](src/i18n/i18n.test.ts) traverses TSX ASTs (`ts.createSourceFile`) to block untranslated JSX text, expression literals, and accessibility attributes, paired with 7-locale 100% key parity and 126-render zero horizontal overflow E2E ([`e2e/flows.spec.ts`](e2e/flows.spec.ts)).
- **Night-Arrival Tokens & Accessibility**: 4-tier dark surface tokens, split graphic/text amber contrast (3:1 / 4.5:1), Windows `forced-colors` border preservation across 11 component classes ([`e2e/a11y.spec.ts`](e2e/a11y.spec.ts)), and timezone-independent KST timetable tests ([`e2e/next-train.spec.ts`](e2e/next-train.spec.ts)).
- **Bundle Budget & PR Previews**: [`scripts/check-bundle-budget.mts`](scripts/check-bundle-budget.mts) enforces the 550KB single JS chunk cap (513.4KB actual), 14MB total precache cap (12.09MB / 378 files actual), and 11 required offline routes. [`.github/workflows/preview.yml`](.github/workflows/preview.yml) runs budget checks and uploads Cloudflare Workers PR preview aliases (`pr-<number>`).

## Project Structure

- **Frontend & Libraries**: Next.js 16 static export (`output: "export"`), React 19, TypeScript, Tailwind CSS v4, shadcn/ui, Zod, date-fns, nuqs, es-toolkit
- **Content**: `src/content/claims.json` (58 facts: 56 B, 2 C), `phrases.json` (34 cards), `timetables.json` (26x2 AREX Express trips), `links.json` (7 registered links)
- **Hosting**: Cloudflare Workers static assets (`wrangler.jsonc`), uploading only `out/`

```text
src/app/[lang]/     8 screen routes (gate, card, arex, station, transit, dining, emergency, staff)
src/components/     flows, route map, "Show big", brand assets, ui/
src/content/        claims, phrases, timetables, links, and Zod schemas
src/station-map/    Seoul Station & 4 hub station graphs and build-time SVG layout
src/lib/            next-train schedule math, bundle budget utilities
src/i18n/           7 language packs (en, ja, zh-CN, zh-TW, fr, es, ro)
scripts/            content check, source watch, bundle budget, service worker & CSP, static guards
e2e/                Playwright E2E tests (flows, offline, CSP, a11y, next train, brand)
```

## Testing

- **Unit & Static Verification (Vitest)**: [`schema.test.ts`](src/content/schema.test.ts), [`i18n.test.ts`](src/i18n/i18n.test.ts), [`graph.test.ts`](src/station-map/graph.test.ts), [`postbuild.test.ts`](scripts/postbuild.test.ts), [`sources.test.ts`](scripts/sources.test.ts), [`timetable.test.ts`](scripts/timetable.test.ts), [`useFlowHistory.test.ts`](src/components/useFlowHistory.test.ts), [`next-departures.test.ts`](src/lib/next-departures.test.ts)
- **Browser E2E (Playwright + `serve-out.mjs`)**: [`offline.spec.ts`](e2e/offline.spec.ts), [`csp.spec.ts`](e2e/csp.spec.ts), [`a11y.spec.ts`](e2e/a11y.spec.ts), [`flows.spec.ts`](e2e/flows.spec.ts), [`flow-steps.spec.ts`](e2e/flow-steps.spec.ts), [`next-train.spec.ts`](e2e/next-train.spec.ts), [`brand.spec.ts`](e2e/brand.spec.ts)

| Command | Description |
| --- | --- |
| `npm run verify:fast` | Content schema & numeric sync, lint, typecheck, format check, Vitest (station graph invariants, TS AST i18n), static guards |
| `npm run check:budget` | Validates bundle budget (550KB JS chunk, 14MB total precache) and required offline routes on `out/` |
| `npm run verify` | Runs `verify:fast`, builds static export (`out/`, `sw.js`, `_headers`), and runs full Playwright E2E |
| `npm run deploy` | Builds and deploys `out/` to Cloudflare Workers static assets |

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs `check` and `e2e` in parallel, then deploys the exact E2E-verified `out/` artifact to Cloudflare Workers on `main`.

## Getting Started

Requires Node 22.

```bash
npm ci
npm run dev        # http://localhost:3000
```

## Current Status & Scope

All 8 full-trip scenarios across 7 languages, Service Worker offline precaching, and Cloudflare Workers static deployment are live in production.

- **Next steps**: On-site verification (upgrading 56 B-grade and 2 C-grade claims to A-grade field checks) across Seoul Station and the 4 city hubs, alongside native-speaker review across the 34 localized phrase cards.
