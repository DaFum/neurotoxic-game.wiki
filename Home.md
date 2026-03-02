# Overview

**Files included in this overview:**
* `.claude/skills/mega-lint-snapshot/scripts/format-report.mjs`
* `.devin/wiki.json`
* `.github/copilot-instructions.md`
* `.jscpd.json`
* `.jscpdignore`
* `AGENTS.md`
* `CLAUDE.md`
* `README.md`
* `eslint.config.js`
* `package-lock.json`
* `package.json`
* `src/assets/rhythm_songs.json`
* `src/utils/socialEngine.js`
* `src/context/gameReducer.js`
* `src/data/songs.js`
* `src/hooks/useRhythmGameLogic.js`
* `src/scenes/MainMenu.jsx`
* `src/scenes/Overworld.jsx`
* `src/scenes/PostGig.jsx`
* `src/utils/AudioManager.js`
* `src/utils/audioEngine.js`
* `src/utils/economyEngine.js`
* `src/utils/rhythmUtils.js`
* `tests/economyEngine.test.js`
* `tests/gameReducer.test.js`
* `tests/performance/contextBenchmark.test.jsx`
* `tests/performance/rhythmUtils.bench.js`
* `tests/rhythmUtils.test.js`
* `tests/socialEngine.test.js`

**Purpose:** This page serves as the canonical landing point for contributors to the NEUROTOXIC: GRIND THE VOID v3.0 codebase. It provides a high-level map from game concepts to implementation files, explains the core gameplay loop, and directs readers to specialized documentation for deep dives into individual subsystems.

**Scope:** This overview covers architectural patterns, scene flow, state management, and the relationship between major subsystems. For detailed implementation guidance within specific modules, consult the `AGENTS.md` files in each `src/` subdirectory (see Project Structure). For system-level diagrams and data flow analysis, see `docs/ARCHITECTURE.md`. For scene transition rules and state machine documentation, see `docs/STATE_TRANSITIONS.md`.

**Documentation Boundaries:** This is a frontend-only single-page application with no backend, no API layer, no server-side rendering, and no multiplayer networking. All game state persists to `localStorage` via `src/context/GameState.jsx` (#256-288). Audio synthesis and playback happen entirely in the browser using Tone.js and the Web Audio API. Canvas rendering is handled by Pixi.js 8. The focus of this documentation is on why systems exist and how they interact, not exhaustive API reference material.

## What is NEUROTOXIC?

NEUROTOXIC: GRIND THE VOID is a web-based roguelike tour manager combined with a 3-lane rhythm action game. The player manages a Death Grindcore band touring procedurally-generated venues across Germany. Gameplay alternates between strategic overworld decisions (route planning, resource management, event responses) and tactical rhythm performances (60fps Pixi.js note highway with frame-perfect timing).

**Key Technologies:**
* **React 19.2.4 + Vite 7.3.1:** Component framework and build pipeline
* **Pixi.js 8.16.0:** High-performance 2D canvas rendering at 60fps
* **Tone.js 15.1.22:** Web Audio synthesis and scheduling
* **Tailwind CSS 4.1.18:** Utility-first styling with brutalist aesthetic
* **Framer Motion 12.34.0:** UI transitions and animation

> **Critical Constraint:** React, Vite, and Tailwind versions are pinned and must not be upgraded without coordinated migration work. See `package.json` (#29-31, #54, #56).

**Sources:** `README.md` (#1-68), `package.json` (#21-31), `CLAUDE.md` (#1-68)

## Gameplay Loop and Scene Flow

The game is structured as a finite state machine with nine discrete scenes. Scene transitions are initiated by dispatching `ActionTypes.CHANGE_SCENE` actions through `src/context/GameState.jsx` (#89-92) which calls `changeScene()`. The reducer handles scene changes at `src/context/gameReducer.js` (#54-56).

### Scene Transition Diagram


### Scene Implementation Details

| Scene | File | Primary Hook/Logic | Key Responsibilities |
| :--- | :--- | :--- | :--- |
| **INTRO** | `src/scenes/IntroVideo.jsx` | N/A | Plays intro video, transitions to MENU |
| **MENU** | `src/scenes/MainMenu.jsx` (#15-214) | `useAudioControl()` | Audio bootstrap via `audioManager.ensureAudioContext()`, save loading via `loadGame()`, state reset via `resetState()` |
| **OVERWORLD** | `src/scenes/Overworld.jsx` (#18-335) | `useTravelLogic()` (565 lines) | Map navigation, travel execution, refuel/repair, event triggers, ambient audio resume |
| **PREGIG** | `src/scenes/PreGig.jsx` | N/A | Setlist selection (max 3 songs), gig modifiers (catering, promo, soundcheck), harmony validation |
| **GIG** | `src/scenes/Gig.jsx` | `useRhythmGameLogic()` (84 lines) | 3-lane rhythm game, Pixi rendering, audio playback, scoring, combo tracking |
| **POSTGIG** | `src/scenes/PostGig.jsx` (#18-427) | N/A | Financial breakdown (`calculateGigFinancials()`), social media post selection (`resolvePost()`), bankruptcy check |
| **GAMEOVER** | `src/scenes/GameOver.jsx` | N/A | Game-over screen, restart option |
| **SETTINGS** | `src/scenes/Settings.jsx` | N/A | Volume controls, CRT effect toggle, log level |
| **CREDITS** | `src/scenes/Credits.jsx` | N/A | Credits display |

**Sources:** `src/context/gameReducer.js` (#54-56), `src/context/GameState.jsx` (#89-92), `src/scenes/Overworld.jsx` (#18-335), `src/scenes/PostGig.jsx` (#18-427), `src/utils/economyEngine.js` (#314-430)

## System Architecture Overview

The codebase follows a strict layered architecture with unidirectional dependencies: Presentation → Orchestration → State/Logic → Data. Reverse imports (e.g., utils importing from scenes) are prohibited and enforced via ESLint rules at `eslint.config.js` (#45-56).

### Layered Architecture Diagram


**Key Architectural Principles:**
* **State Centralization:** All game state flows through `GameStateProvider` at `src/context/GameState.jsx` (#59-508). Components access state via `useGameState()` hook and dispatch typed actions from `src/context/gameReducer.js` (#24-46).
* **Pure Function Engines:** Core game logic in `src/utils/` consists of deterministic pure functions that take inputs and return outputs without side effects (e.g., `calculateGigFinancials()`, `checkEvent()`, `calculateDailyUpdates()`). This enables unit testing without mocks (see `tests/economyEngine.test.js`).
* **Side-Effect Isolation:** Side effects are confined to three boundaries:
  * *Audio:* `src/utils/AudioManager.js` (#9-314) and `src/utils/audio/` modules
  * *Storage:* `src/utils/errorHandler.js` (#90-111) `safeStorageOperation()` wrapper
  * *Rendering:* `src/components/PixiStageController.js` (#1-229) Pixi lifecycle
* **Hook Composition:** Complex orchestration logic lives in custom hooks (e.g., `useTravelLogic()`, `useRhythmGameLogic()`). The rhythm game hook at `src/hooks/useRhythmGameLogic.js` (#13-84) composes five specialized sub-hooks from `src/hooks/rhythmGame/` for separation of concerns.

**Sources:** `src/context/GameState.jsx` (#59-508), `src/context/gameReducer.js` (#24-46), `src/utils/AudioManager.js` (#9-314), `src/hooks/useRhythmGameLogic.js` (#13-84), `eslint.config.js` (#45-56)

## Core Subsystems Quick Reference

This table maps high-level game systems to their primary implementation files and key entry-point functions. Use this as a jumping-off point when investigating specific features.

| Subsystem | Primary Files | Key Functions/Classes | Lines | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **State Management** | `src/context/GameState.jsx`<br>`src/context/gameReducer.js`<br>`src/context/actionCreators.js` | `GameStateProvider`<br>`useGameState()`<br>`gameReducer()`<br>`ActionTypes` | ~600 | Centralized state via React Context + useReducer. All state mutations flow through typed actions. |
| **Audio System** | `src/utils/AudioManager.js`<br>`src/utils/audio/setup.js`<br>`src/utils/audio/playback.js`<br>`src/utils/audio/procedural.js` | `audioManager.init()`<br>`audioManager.startAmbient()`<br>`setupAudio()`<br>`startGigPlayback()`<br>`startMetalGenerator()` | ~2,600 | Tone.js lifecycle, gig playback with 4-tier fallback (OGG → MIDI → procedural → silent), ambient music, SFX. |
| **Rhythm Game** | `src/hooks/useRhythmGameLogic.js`<br>`src/hooks/rhythmGame/useRhythmGameLoop.js`<br>`src/hooks/rhythmGame/useRhythmGameScoring.js`<br>`src/utils/rhythmUtils.js` | `useRhythmGameLogic()`<br>`update()` (game loop)<br>`checkHit()`<br>`generateNotesForSong()` | ~900 | 3-lane note highway, hit detection, combo tracking, timing synchronization. Orchestrated by 84-line coordinator composing 5 sub-hooks. |
| **Pixi Rendering** | `src/components/PixiStageController.js`<br>`src/components/stage/NoteManager.js`<br>`src/components/stage/LaneManager.js` | `PixiStageController` component<br>`NoteManager` class<br>`LaneManager` class | ~700 | Pixi.js Application lifecycle, 60fps ticker, sprite pool management, note rendering, lane visuals, crowd animations. |
| **Economy** | `src/utils/economyEngine.js` | `calculateGigFinancials()`<br>`calculateTravelExpenses()`<br>`calculateFuelCost()`<br>`shouldTriggerBankruptcy()` | 430 | Gig revenue/expense calculations, travel costs, fuel consumption, bankruptcy detection. |
| **Event System** | `src/utils/eventEngine.js`<br>`src/data/events/index.js` | `checkEvent()`<br>`resolveChoice()`<br>`processOptions()` | 295 | Random event selection with 5-tier prioritization, skill checks, effect application via delta system. |
| **Travel & Map** | `src/hooks/useTravelLogic.js`<br>`src/utils/mapGenerator.js` | `useTravelLogic()`<br>`MapGenerator.generateMap()` | 565 + 279 | Graph traversal, tick-based travel progression, fuel burn, day advancement, procedural map generation (~45 venues). |
| **Social Media** | `src/utils/socialEngine.js` | `calculateViralityScore()`<br>`generatePostOptions()`<br>`resolvePost()`<br>`calculateSocialGrowth()` | 150 | Post-gig viral mechanics, platform-specific follower growth, reputation decay. |
| **Purchases** | `src/hooks/usePurchaseLogic.js`<br>`src/data/upgrades.js`<br>`src/data/hqItems.js` | `usePurchaseLogic()`<br>`handleBuy()`<br>`canAfford()`<br>`isItemOwned()` | 415 | Upgrade purchases (VAN/GEAR/MERCH/PROMO), item ownership tracking, affordability checks. |
| **Simulation** | `src/utils/simulationUtils.js` | `calculateDailyUpdates()`<br>`getGigModifiers()`<br>`calculateGigPhysics()` | 230 | Daily living costs, harmony/mood drift mechanics, stamina decay, gig modifier effects. |

**Sources:** `src/context/GameState.jsx` (#59-508), `src/utils/AudioManager.js` (#9-314), `src/hooks/useRhythmGameLogic.js` (#13-84), `src/utils/economyEngine.js` (#1-459), `src/utils/eventEngine.js` (#1-295)

## Project Structure and Navigation Guide

The repository is organized into functional modules with nested `AGENTS.md` files providing domain-specific guidance. When modifying code in a particular directory, always consult the local `AGENTS.md` first to understand constraints, patterns, and integration contracts.

### Directory Structure

```text
neurotoxic-game/
├── docs/                          # System-level documentation
│   ├── ARCHITECTURE.md            # Module relationships, data flow diagrams
│   ├── STATE_TRANSITIONS.md      # Scene state machine, transition rules
│   ├── CODING_STANDARDS.md       # JavaScript/React conventions
│   └── TAILWIND_V4_PATTERNS.md   # Tailwind v4 syntax migration guide
│
├── src/
│   ├── context/                   # State management (see src/context/AGENTS.md)
│   │   ├── GameState.jsx          # Provider + useGameState() hook
│   │   ├── gameReducer.js         # ActionTypes enum + reducer logic
│   │   ├── actionCreators.js      # Typed action factory functions
│   │   └── initialState.js        # Default state shape
│   │
│   ├── hooks/                     # Custom React hooks (see src/hooks/AGENTS.md)
│   │   ├── useTravelLogic.js      # Travel orchestration (565 lines)
│   │   ├── usePurchaseLogic.js    # Purchase orchestration (415 lines)
│   │   ├── useRhythmGameLogic.js  # Rhythm game coordinator (84 lines)
│   │   └── rhythmGame/            # Decomposed rhythm sub-hooks
│   │
│   ├── scenes/                    # Game screens (see src/scenes/AGENTS.md)
│   │   ├── MainMenu.jsx           # Entry point, audio bootstrap
│   │   ├── Overworld.jsx          # Map navigation hub
│   │   ├── PreGig.jsx             # Setlist selection, gig prep
│   │   ├── Gig.jsx                # Rhythm game scene
│   │   └── PostGig.jsx            # Financial results, social post
│   │
│   ├── utils/                     # Pure functions + side-effect services (see src/utils/AGENTS.md)
│   │   ├── AudioManager.js        # Audio singleton (314 lines)
│   │   ├── audio/                 # Modularized audio subsystem (6 files, ~2,600 lines)
│   │   ├── economyEngine.js       # Financial calculations (430 lines)
│   │   ├── eventEngine.js         # Event resolution (295 lines)
│   │   ├── rhythmUtils.js         # Note generation, hit detection (311 lines)
│   │   ├── simulationUtils.js     # Daily updates, drift mechanics (230 lines)
│   │   ├── socialEngine.js        # Viral mechanics (150 lines)
│   │   └── mapGenerator.js        # Procedural map (279 lines)
│   │
│   ├── components/                # Game components (see src/components/AGENTS.md)
│   │   ├── PixiStageController.js # Pixi Application lifecycle (229 lines)
│   │   ├── stage/                 # Pixi stage managers (NoteManager, LaneManager, etc.)
│   │   ├── EventModal.jsx         # Event UI overlay
│   │   └── GigHUD.jsx             # Rhythm game HUD
│   │
│   ├── ui/                        # Design system (see src/ui/AGENTS.md)
│   │   ├── GlitchButton.jsx       # Primary brutalist button
│   │   ├── BandHQ.jsx             # Band management interface
│   │   ├── ToastOverlay.jsx       # Notification system
│   │   └── shared/                # Reusable primitives (StatBox, ProgressBar, etc.)
│   │
│   ├── data/                      # Static game data (see src/data/AGENTS.md)
│   │   ├── events/                # Event database (band.js, financial.js, gig.js, etc.)
│   │   ├── venues.js              # ~45 German venues
│   │   ├── songs.js               # Setlist tracks
│   │   ├── upgrades.js            # VAN/GEAR/MERCH/PROMO items
│   │   └── characters.js          # Default band members
│   │
│   └── assets/                    # Audio files
│       ├── rhythm_songs.json      # MIDI chart data
│       └── *.ogg, *.mid           # Audio buffers, MIDI files
│
├── tests/                         # Unit tests (node:test + tsx)
│   ├── economyEngine.test.js      # Economy calculations
│   ├── eventEngine.test.js        # Event resolution
│   ├── rhythmUtils.test.js        # Hit detection, timing
│   └── goldenPath.test.js         # Integration test (full loop)
│
├── e2e/                           # Playwright end-to-end tests
│
├── .claude/                       # Claude Code skills (28 custom workflows)
├── .github/                       # CI/CD workflows
│   ├── workflows/deploy.yml       # GitHub Pages deployment
│   ├── workflows/super-linter.yml # ESLint on PR
│   └── agents/                    # AI agent instructions
│
├── package.json                   # Dependencies + scripts
├── vite.config.js                 # Vite build configuration
├── eslint.config.js               # ESLint flat config
├── tailwind.config.js             # Tailwind v4 theme
├── .nvmrc                         # Node.js 22.3.0+ requirement
└── AGENTS.md                      # Root routing to nested AGENTS.md files
```

## Navigation Strategy for New Contributors

* **Start with the gameplay loop:** Read `src/scenes/Overworld.jsx` (#18-335), `src/scenes/PreGig.jsx`, `src/scenes/Gig.jsx`, and `src/scenes/PostGig.jsx` (#18-427) to understand the player experience.
* **Understand state flow:** Read `src/context/GameState.jsx` (#59-508) to see how `useGameState()` provides state and dispatch helpers. Then read `src/context/gameReducer.js` (#288-377) to see how actions mutate state.
* **Inspect a subsystem:** Pick an area of interest from the table above and read its primary files. For audio, start with `src/utils/AudioManager.js` (#9-314). For rhythm, start with `src/hooks/useRhythmGameLogic.js` (#13-84).
* **Consult AGENTS.md:** Before modifying code, read the relevant `AGENTS.md` file in that directory. For example, if editing `src/utils/economyEngine.js`, read `src/utils/AGENTS.md` for constraints around pure functions, testing expectations, and integration contracts.
* **Review tests:** Most utility modules have corresponding test files in `tests/`. Reading tests clarifies expected behavior and edge cases.

**Sources:** `AGENTS.md` (#1-231), `README.md` (#1-68), `package.json` (#1-62)

---

## State Management and Action Flow



All game state is managed by a single React Context provider at `src/context/GameState.jsx` (#59-508). Components consume state via the `useGameState()` hook at `src/context/GameState.jsx` (#518-533) and dispatch typed actions through action creators at `src/context/actionCreators.js`.

### State Shape Overview

The state object returned by `useGameState()` contains these slices:

| Slice | Type | Key Fields | Purpose |
| :--- | :--- | :--- | :--- |
| **player** | Object | `money`, `day`, `fame`, `location`, `currentNodeId`, `van.fuel`, `van.condition` | Player resources, position, reputation |
| **band** | Object | `members[]`, `harmony`, `inventory`, `performance` | Band composition, cohesion, gear |
| **social** | Object | `instagram`, `tiktok`, `youtube`, `viral`, `recentPosts[]` | Social media metrics |
| **settings** | Object | `crtEnabled`, `logLevel` | User preferences (persisted globally) |
| **gameMap** | Object | `nodes{}`, `connections[]` | Procedurally generated venue graph |
| **currentGig** | Object | `name`, `capacity`, `price`, `pay`, `diff` | Active gig context |
| **setlist** | Array | Song IDs or objects | Playlist for current gig |
| **lastGigStats**| Object | `score`, `combo`, `misses`, `peakHype` | Performance metrics from completed gig |
| **activeEvent** | Object | Event object or null | Current blocking event (modal) |
| **toasts** | Array | Toast notification objects | Temporary UI messages |
| **gigModifiers**| Object | `catering`, `promo`, `soundcheck`, etc. | Pre-gig buffs/purchases |

**State Invariants (enforced by reducer):**
* `player.money >= 0` (clamped at `src/context/gameReducer.js` #70-73)
* `band.harmony` range 1-100 (clamped at `src/context/gameReducer.js` #90-92)
* Scene must be valid string (enforced at `src/context/gameReducer.js` #222-232)

### Action Dispatch Pattern

**Example:** Applying gig earnings in `src/scenes/PostGig.jsx` (#120-123).

1.  Scene calls `updatePlayer({ money: newMoney, fame: player.fame + fameGain })`.
2.  This dispatches `createUpdatePlayerAction()` from `src/context/actionCreators.js`.
3.  Reducer handles `ActionTypes.UPDATE_PLAYER` at `src/context/gameReducer.js` (#66-76).
4.  Money is clamped via `Math.max(0, mergedPlayer.money)` at line 72.
5.  New state returned, components re-render.

**Sources:** `src/context/GameState.jsx` (#59-533), `src/context/gameReducer.js` (#66-76), `src/context/actionCreators.js`, `src/scenes/PostGig.jsx` (#120-123)

---

## Audio System Architecture



The audio subsystem spans ~2,600 lines across 7 files and provides:

* Ambient music (MIDI synthesis or OGG buffers)
* Gig playback (4-tier fallback: OGG excerpt → MIDI → procedural → silent)
* Sound effects (hit, miss, travel, cash, menu)
* Volume control (music and SFX sliders)

### Audio Module Hierarchy

**Key Entry Points:**
* **Audio Bootstrap:** `src/scenes/MainMenu.jsx` (#82) calls `audioManager.ensureAudioContext()` after user gesture (browser autoplay policy requirement).
* **Ambient Music:** `src/scenes/Overworld.jsx` (#82) calls `audioManager.resumeMusic()` which starts ambient playback via `src/utils/AudioManager.js` (#153-176).
* **Gig Playback:** `src/hooks/rhythmGame/useRhythmGameAudio.js` orchestrates gig audio via `startGigPlayback()` from `src/utils/audio/playback.js`.
* **Sound Effects:** Components call `audioManager.playSFX('hit')` which routes to `src/utils/audio/playback.js` SFX pool.

**Fallback Chain** (implemented in `src/utils/audio/playback.js` #1-582):
1.  Try loading OGG buffer from `src/assets/` (fastest, best quality)
2.  Fall back to MIDI file playback via Tone.js (good quality, no files needed if embedded)
3.  Fall back to procedural synthesis via `src/utils/audio/procedural.js` (#1-813)
4.  Silent mode if all fail (visual-only rhythm game)

**Sources:** `src/utils/AudioManager.js` (#9-314), `src/utils/audioEngine.js` (#1-47), `src/utils/audio/setup.js` (#1-548), `src/utils/audio/playback.js` (#1-582), `src/utils/audio/procedural.js` (#1-813)

---

## Rhythm Game Implementation



The rhythm game is a 3-lane note highway rendered at 60fps via Pixi.js. The implementation is decomposed into 5 specialized sub-hooks orchestrated by a single 84-line coordinator at `src/hooks/useRhythmGameLogic.js` (#13-84).

### Rhythm Game Hook Composition

**Data Flow:**
* **Initialization:** `useRhythmGameLogic()` at `src/hooks/useRhythmGameLogic.js` (#13-84) receives context from `useGameState()` (setlist, band, gigModifiers).
* **Note Generation:** `src/utils/rhythmUtils.js` (#179-257) `parseSongNotes()` reads from `src/assets/rhythm_songs.json` and produces note objects with `{ time, laneIndex, hit, visible }`.
* **Game Loop:** `useRhythmGameLoop()` at `src/hooks/rhythmGame/useRhythmGameLoop.js` provides `update(deltaTime)` function called each frame by Pixi ticker. Loop advances note positions and triggers spawn/despawn.
* **Input Handling:** `useRhythmGameInput()` at `src/hooks/rhythmGame/useRhythmGameInput.js` normalizes keyboard and touch events into `registerInput(laneIndex)` calls.
* **Hit Detection:** `useRhythmGameScoring()` at `src/hooks/rhythmGame/useRhythmGameScoring.js` calls `checkHit()` from `src/utils/rhythmUtils.js` (#287-311) using binary search for $O(\log n + k)$ complexity.
* **Rendering:** `src/components/PixiStageController.js` (#1-229) manages Pixi Application lifecycle. Stage managers in `src/components/stage/` handle sprite creation/recycling, visual feedback, and effects.
* **Timing Source:** Audio is authoritative. `AudioContext.currentTime` (via `src/utils/audio/setup.js`) drives synchronization. Visual note positions calculated from `currentTime + leadInTime - noteTime`.

**Sources:** `src/hooks/useRhythmGameLogic.js` (#13-84), `src/hooks/rhythmGame/useRhythmGameLoop.js`, `src/hooks/rhythmGame/useRhythmGameScoring.js`, `src/utils/rhythmUtils.js` (#287-311), `src/components/PixiStageController.js` (#1-229)

---

## Testing and Quality Assurance

The project uses Node.js built-in `node:test` module (no Jest) with `tsx` for ESM transpilation. Run tests via `npm run test` (see `package.json` #12).

**Test Organization:**
* **Unit tests:** `tests/` directory mirrors `src/` structure
* **Integration test:** `tests/goldenPath.test.js` covers full gameplay loop
* **E2E tests:** `e2e/` directory uses Playwright (run via `npm run test:e2e`)

### Critical Test Files

| Test File | Lines | Coverage | Purpose |
| :--- | :--- | :--- | :--- |
| `tests/economyEngine.test.js` (#1-459) | 459 | `calculateGigFinancials()`, `calculateTravelExpenses()`, `shouldTriggerBankruptcy()` | Verify financial calculations, fame scaling, modifier effects |
| `tests/eventEngine.test.js` | ~300 | `checkEvent()`, `resolveChoice()`, skill checks | Event selection algorithm, outcome resolution |
| `tests/rhythmUtils.test.js` (#1-312) | 312 | `checkHit()`, `calculateTimeFromTicks()`, tempo map | Hit detection binary search, MIDI timing |
| `tests/socialEngine.test.js` (#1-312) | 312 | `calculateViralityScore()`, `resolvePost()` | Viral mechanics, platform multipliers |
| `tests/gameReducer.test.js` (#1-377) | 377 | All `ActionTypes` handlers | State mutations, clamping, invariants |
| `tests/goldenPath.test.js` | ~200 | Full scene flow | Integration test: MENU → OVERWORLD → PREGIG → GIG → POSTGIG |

**Testing Pure Functions:** Most `src/utils/` modules export deterministic pure functions. Tests use simple assert patterns without mocks:

```javascript
// Example from economyEngine.test.js:45-69
test('calculateGigFinancials handles base case with ticket sales and guarantee', () => {
  const gigData = buildGigData()
  const result = calculateGigFinancials(
    gigData, 80 /* performanceScore */, { hype: 80 },
    buildModifiers(), buildInventory(), 100 /* playerFame */, buildGigStats()
  )
  
  assert.ok(result.income.total > 0, 'Should have positive income')
  assert.ok(result.expenses.total > 0, 'Should have expenses')
  assert.equal(result.net, result.income.total - result.expenses.total)
})
```

**CI/CD:** GitHub Actions workflows at `.github/workflows/` run on push/PR:

* `deploy.yml`: Builds and deploys to GitHub Pages
* `super-linter.yml`: Runs ESLint with inline PR annotations
* `lint-fix-preview.yml`: Auto-fixes formatting and posts preview

**Sources:** `package.json` (#12), `tests/economyEngine.test.js` (#45-69), `tests/rhythmUtils.test.js` (#1-312), `tests/gameReducer.test.js` (#1-377)

## Getting Started Checklist

**Prerequisites:**
* Node.js ≥ 22.3.0 (run `nvm use` to align with `.nvmrc`)
* npm (included with Node.js)

**Setup Steps:**
1. Clone repository: `git clone https://github.com/DaFum/neurotoxic-game`
2. Install dependencies: `npm install`
3. Start dev server: `npm run dev` (opens at `http://localhost:5173`)
4. Run tests: `npm run test`
5. Build production: `npm run build` (output to `dist/`)

**First Contribution Workflow:**
1. Read root `AGENTS.md` (#1-231) for project overview.
2. Pick a subsystem from the Core Subsystems Quick Reference.
3. Read relevant `src/*/AGENTS.md` file for domain constraints.
4. Read corresponding test file in `tests/` to understand expected behavior.
5. Make changes, run `npm run lint` + `npm run test` + `npm run build`.
6. Commit using Conventional Commits format (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`).

**Key Commands:**

    npm run dev        # Vite dev server (HMR enabled)
    npm run build      # Production build to dist/
    npm run preview    # Preview production build locally
    npm run test       # Node test runner with tsx
    npm run test:e2e   # Playwright end-to-end tests
    npm run lint       # ESLint (see eslint.config.js)
    npm run lint:fix   # Auto-fix lint issues
    npm run format     # Prettier --write .

**Sources:** `README.md` (#30-51), `package.json` (#6-14), `AGENTS.md` (#39-47), `.nvmrc`

## Further Reading

* `docs/ARCHITECTURE.md`: Detailed system diagrams, module relationships, dependency analysis
* `docs/STATE_TRANSITIONS.md`: State machine rules, scene transition contracts
* `docs/CODING_STANDARDS.md`: JavaScript/React conventions, naming patterns
* `docs/TAILWIND_V4_PATTERNS.md`: Tailwind v4 syntax migration guide (CSS variable patterns)
* `.github/copilot-instructions.md` (#1-298): AI assistant guidance with code style rules
* `CLAUDE.md` (#1-300): Claude-specific instructions and quick reference
* **Nested AGENTS.md files:** Domain-specific rules in each `src/*/AGENTS.md`

For questions or contributions, refer to the appropriate `AGENTS.md` file for the module you're working on. The root `AGENTS.md` (#1-231) acts as a router to specialized guidance.