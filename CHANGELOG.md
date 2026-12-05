# Changelog

All notable changes to the Symaira public website are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Desktop and Brain are presented as one product, "Symaira": a single `#/symaira` page and product card, `brew install symvault symaira symcockpit symeraseme symfritz` plus the `symaira-app` cask, and one `symaira agents` MCP entry; `#/brain` and `#/desktop` keep working and land on the new page. The public tool count is six (Vault, Symaira, Browse, EraseMe, Cockpit, Fritz)
- Brand refresh to the approved Liquid Topography system from `symaira-appkit`: canvas `#1C1C1B` / surface `#141413` / champagne `#E0D2BA` tokens, Google Sans Flex (original font served locally, no CDN) replacing Roboto Flex, AppKit line icons replacing the Lucide icon package, current topography shader (no per-level band tint, random start terrain)
- Surfaces are opaque with 1px lines: removed glows, gradients on text/surfaces, drop shadows, ambient blobs, hero aura/rings/shockwave, logo watermarks and per-product accent hues (champagne is the only accent); primary action is ink-filled, selection uses the `selected` role, and a 2px `:focus-visible` ring is global
- `og:image`/`twitter:image` now point at `https://symaira.com/og-image.png` (1200x630) with alt text; `theme-color` is `#1C1C1B`; `public/vault/index.html` redirect stub uses the same canvas/ink/champagne
- Regenerated the complete favicon/touch-icon family, README preview and 1200x630 OpenGraph image from the reviewed AppKit assets; webmanifest colors use the same canvas
- `npm run build` verifies both the approved icon family and byte-identical marketing exports in the output directory; `DIST_DIR` supports isolated external build output
- Mobile navigation uses real 44px minimum touch bounds instead of overlapping invisible hit areas

### Removed
- Symaira Terminal und Symaira Vibecoder wurden eingestellt: Produktseiten, Routen (`#/terminal`, `#/vibecoder`), Demos, EN/DE-Copy, Homebrew-Befehle, JSON-LD-Einträge und `llms.txt`-Abschnitte entfernt. Die Tool-Zahl sinkt von neun auf sieben; alte Deep-Links fallen auf die Startseite zurück

### Changed
- Site now reflects the August 2026 repo consolidation: 17 tool pages reduced to the nine remaining tools (Vault, Brain, Desktop, Browse, EraseMe, Terminal, Cockpit, Vibecoder, Fritz), with the absorbed tools described as features of their new home
- New product pages, demos, routes and EN/DE copy for Symaira Brain, Symaira Browse and Symaira Cockpit; Desktop copy rewritten around the composition shell and its nested modules
- Stack page updated: Homebrew install commands, MCP config sample, example workflows and tool grid rebuilt around the nine tools
- SEO/GEO surfaces refreshed: index.html meta + JSON-LD ItemList, `public/llms.txt` (including a note on which tool absorbed which), and `public/sitemap.xml`

### Removed
- Product pages, routes, demos and translation keys for Memory, Seek, Fetch, Scope, Operate, Tune, Guard, Print, Skills, Ingest and Meet
- Symaira Tune paid-demand funnel: `TuneEditions`, `TuneFunnel`, `src/config/tune.ts` and their suites, plus the Tune-only page-view tracking

## [0.1.2] - 2026-08-18

### Fixed
- Cookie consent reset no longer throws when browser storage is blocked; the consent banner now reliably re-appears on revocation (#43)

### Tests / CI
- ToolPage behavior suite added (15 tests: route matching, FAQ accordion, copy-to-clipboard, consent-gated tracking, demo types); coverage gate extended to ToolPage.tsx — 76 tests, lines 96.65% (#45)

## [0.1.1] - 2026-08-13

### Changed
- Smaller site payload: unreferenced product logos removed, referenced logos compressed (#40)
- Runtime dependency updates: react 19.2.8, lucide-react 1.31.0, roboto-flex 5.3.0 (#32)

### Fixed
- Stale tool count (16 → 17) and missing Symaira Meet entry in meta/JSON-LD (#28)

### Tests / CI
- Coverage suites for cookie consent, language detection and routing; 61 tests, lines 96.95% (#39)
- CI and release badges added to README (#30)
- Dev/CI dependency bumps: @types/node 26, actions/checkout 7, actions/setup-node 7 (#29, #31, #34)

## [0.1.0] - 2026-08-07

First release of the Symaira public website.

### Added
- Full Symaira brand homepage redesign: interactive hero with gravity-orbit animation, shockwave effects, sand background, Warm Sand dark theme
- Product showcase covering all Symaira tools (Memory, Seek, Terminal, Fetch, Vibecoder, Scope, Operate, Tune, Meet, vault, and more) with dedicated tool subpages
- Symaira AI Stack page, tool inventory refresh, and SEO/GEO overhaul
- Symaira Meet beta product page with honest beta positioning
- Symaira Tune repositioning: edition and pricing comparison, paid-demand validation funnel with GA4 instrumentation
- EN/DE language toggle with full localization
- Cookie consent management with optional GA4 integration and user opt-in control
- Legal pages (Impressum, Privacy) with obfuscated contact details
- Creator and maintainer panel, contact section
- Made in Germany / German hosting / GDPR-DSGVO compliance indicators
- Site manifest, favicon set, Open Graph meta tags, social preview image
- Pro/Core runtime contracts documented as release-ready

### Fixed
- Routing for vault tool details subpage and vault-pro linking
- Shared Meet terminal demo extracted; Tune copy fallback fixed
- All-Inkl deployment hardened: plaintext FTP replaced by explicit FTPS on port 21
- Feature flags made env-driven to clear CodeQL alerts (security hardening)

### Security
- CodeQL analysis workflow enabled
- Least-privilege permissions on deploy workflow
- Plaintext FTP credentials removed from the deploy path

### Tests / CI
- First test infrastructure: vitest setup, 32 unit/smoke tests, coverage baseline (lines 97.2%)
- PR lint + build + test gate on pull requests
- Community health files (CONTRIBUTING, security policy, etc.)
- Manual dispatch trigger for the deploy workflow
- Dependency bumps: vite 8.2.1, postcss 8.5.26, brace-expansion 5.0.9

[0.1.2]: https://github.com/danieljustus/symaira.com/releases/tag/v0.1.2
[0.1.1]: https://github.com/danieljustus/symaira.com/releases/tag/v0.1.1
[0.1.0]: https://github.com/danieljustus/symaira.com/releases/tag/v0.1.0
