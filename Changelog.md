# Changelog

## Features

### Balance & Economy

- **Soundcheck ROI fix** — Soundcheck fill-rate bonus raised from +10% to +15%, making it a genuine alternative to Promo (different cost bracket, same fill ceiling). (`economyEngine.js`)
- **Guestlist financial effect** — Guestlist modifier now doubles bar-cut revenue (15% → 30%) and displays "VIP Bar Revenue" in the PostGig breakdown. The pre-existing +20% score multiplier is now visible in the economy report. (`economyEngine.js`)
- **Controversy decay acceleration** — Passive controversy decay doubles to −2/day when above the 60-threshold, giving players a genuine recovery path after bad-event sequences. (`simulationUtils.js`)
- **Harmony floor dampener** — Random band events fire at half probability when band harmony falls below 30, preventing death-spiral pileups at the floor. Crisis events (`trigger: 'post_gig'`) are unaffected. (`eventEngine.js`)

### Global Leaderboard (Redis/Vercel)

- Implemented full global leaderboard backed by Redis on Vercel serverless functions.
- Score submission with server-side validation, rate limiting, and sanitization.
- Migrated to `node-redis` v4 API for modern async/await patterns.
- Added comprehensive test coverage for all API paths and edge cases.
- Hardened security: input length caps, type validation, and reject-on-bad-payload.

### Brand Deal System

- Brand deal negotiation minigame with multi-round offer/counter flow.
- Reputation tracking gates deal availability — low-controversy bands unlock premium sponsors.
- Deals feed directly into the economy report alongside gig income.

### Influencer & Relationship Mechanics

- Tiered influencer system (micro → macro → viral) with unlock gates tied to fame level.
- Relationship tracking per-influencer: repeated positive interactions build affinity, enabling trait bonuses.
- Trait system for band members: traits modify event outcomes, scoring multipliers, and harmony drift.
- `checkTraitUnlocks` function gated behind story-flag conditions.

### Brutalist UI Library (v1–v5 rollout)

- Built a complete brutalist component library: `BrutalistButton`, `BrutalistPanel`, `BrutalistCard`, `DeadmanButton`, `UplinkButton`, `Modal` with `UIFrameCorner` decoration.
- All components use CSS custom properties exclusively — no hardcoded hex values.
- `UIFrameCorner` SVG injected into `Modal` and `Panel` for the signature boxy-corner aesthetic.
- Added full suite of brutalist SVG icon components (social platforms, game actions).
- Integrated `CrisisModal` opt2 risk path restored after UI refactor regression.
- Socials button and modal added to the main menu.

### Internationalization (EN/DE)

- Comprehensive i18n rollout with `i18next` — all user-facing strings localized.
- German (`de`) translations provided for: UI labels, venue names, event descriptions, chatter lines, settings, error messages, roadie scene, and leaderboard UI.
- All translation keys namespaced (e.g., `ui:button.save`, `events:band.creative_high.title`).
- Language-switcher localizes its own option labels.
- `BandHQ` tabs, `SetlistTab`, `ShopTab`, `UpgradesTab`, `ChatterOverlay`, and `MapNode` alt-text fully localized.

### Core Game Simulation

- Complete game simulation engine: gig modifiers, `calculateGigPhysics`, daily updates (harmony drift, controversy decay, social growth), and data-integrity checks.
- `simulationUtils.js` covers multi-day simulation paths with deterministic outputs.
- `eventEngine.js` `selectEvent` with weighted probability, `requiredFlag` ×5 boost, and cooldown discipline.
- Tourbus minigame spawn-rate tuning for consistent challenge density throughout a run.
- Roadie minigame: touch controls toggle added for desktop testing/accessibility.

### Map & Overworld

- `MapGenerator` produces connected tour graphs with distinct node types (venue, gas-station, event).
- Distinct icons per location type rendered in the overworld map.
- MapNode focus-state styling for keyboard navigation.
- Reduced click hitbox for dense tour-route nodes to prevent misclicks.

---

## Bug Fixes

### Security & Integrity

- **Prototype pollution** — Hardened `applyEventDelta` to reject `__proto__` / `constructor` property paths. (`eventEngine.js`)
- **Save data sanitization** — `loadSave` now validates and clamps all persisted fields before hydrating state; impossible values (negative money, harmony > 100, unknown scenes) are reset to safe defaults.
- **Error context sanitization** — Cyclic references in error context are pruned before serialization; non-plain error objects are preserved correctly.

### i18n

- Fixed hardcoded fallback strings in multiple UI components that bypassed the i18n system.
- Resolved systematic translation-key mismatches for `gear_theft`, `synergy_moment`, `toxic_infighting`, `van_breakdown_tire`.
- Fixed venue names not resolving to translated strings in travel-confirmation toasts and arrival screens.
- Fixed settings language-option labels not localizing on switch.
- Loaded `events` namespace correctly so event-modal labels rendered in the active language.
- Fixed English chatter lines that leaked through the German locale.
- Fixed `BandHQ` tab black screen caused by i18n `Suspense` boundary bubbling.

### UI

- Fixed `CrisisModal` missing `opt2` risk branch after brutalist UI refactor.
- Fixed `DeadmanButton` firing interval restarts on key-repeat.
- Fixed name input losing focus in `MainMenu` on re-render.
- Fixed `BandHQ` modal stacking context creating black-screen flash when opening over tabs.
- Fixed z-index overlay hierarchy causing inner elements to appear darkened.
- Fixed `UplinkButton` text truncation on narrow viewports.
- Fixed mobile truncation on brutalist button flexbox constraints.
- Fixed SVG icons missing `preserveAspectRatio` — icons now display consistently at all DPRs.
- Adjusted `TikTokIcon` viewBox to prevent shadow clipping.
- Added explicit close button to shared `Modal` component.
- Improved socials modal readability on mobile.

### Audio & Performance

- Fixed `HecklerOverlay` allocating a new `Set` per animation frame — replaced with direct DOM manipulation, eliminating steady-state GC pressure.
- Memoized `chaosStyle` in `useGigEffects` to prevent unnecessary re-renders.
- Refactored `GigHUD` to isolate re-render scope from stats updates.
- Extracted inline style constant in `ChatterOverlay`.
- Optimized `isConnected` map utility to avoid per-call allocation.
- Optimized `calculateNoteY` signature to reduce GC in the Pixi render loop.
- Optimized venue-selection loop in `MapGenerator`.

### State & Logic

- Fixed purchase-logic clamping: resources now correctly floor at 0 on any deduction path.
- Refactored discount-ticket logic to avoid cloning full gig-data objects.
- Fixed `hecklerLogic` projectile-spawn tests for deterministic outcomes.
- Fixed `mapGenerator` error surfacing and test determinism.
- Fixed social-delta validation to reject out-of-range growth values.

---

## Refactors

- **`gameReducer.js` modularization** — Split monolithic reducer into domain handler files (`gigHandlers`, `travelHandlers`, `socialHandlers`, etc.) for maintainability.
- **Audio procedural logic** — Extracted procedural audio generation into modular files, separating MIDI playback from ambient/gig track management.
- **`usePurchaseLogic` helpers** — Extracted repeated purchase-validation patterns into shared helper functions.
- **`calculateFameLevel`** — Extracted from inline closure; `PRACTICE` scene restored to valid scene list.
- **`SettingsPanel`** — Refactored to use accessible `ToggleSwitch` component with proper `role`/`aria-*` attributes.

---

## Tests

- Added unit tests for: `useRhythmGameScoring`, `useRoadieLogic`, `useTourbusLogic`, `useTourbusLogic`, `handleNodeArrival`, `checkTraitUnlocks`, `secureRandom`, `relationship change logic with trait effects`, and `trySpawnProjectile`.
- Added `MapNode.jsx` to UI translation integration test coverage.
- Hardened localization parsing and chatter-parity checks in the test suite.
- Enforced i18n key namespacing in test assertions — un-namespaced keys now fail fast.
- Leaderboard: full test coverage for API validation, Redis integration, and state handling.
- All 989 tests pass (`npm run test`).

---

## CI / Tooling

- Added GitHub Actions workflow for lint/format-fix preview on pull requests.
- Added `analyze-duplicates.js` ESM script for duplicate-code detection on PRs.
- `lint-fix-preview.sh` refactored for reliability and idempotence.
- Upgraded `github-script` action to v7.
- `minimatch` dependency bumped to resolve vulnerability advisory.

---

## Documentation

- Rewrote `CLAUDE.md` and `AGENTS.md` per the `agents-md-writer` Golden Rule: removed discoverable content, enforced actionable-only constraints.
- Domain `AGENTS.md` files written for `context/`, `hooks/`, `scenes/`, `utils/`, `ui/`, `components/`, `data/`.
- I18n requirement (`t('key')` mandatory, both EN+DE) codified in agent guidelines.
- Installed `agents-md-writer` skill (`SKILL.md` naming convention corrected from `Skill.md`).

---

**989/989 tests passing. No regressions.**