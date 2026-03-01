To create a paragraph, simply create a block of text that is not separated by one or more blank lines. Blocks of text separated by one or more blank lines will be parsed as paragraphs.

If you want to create a line break, end a line with two or more spaces, then hit Return/Enter


Markdown supports two header formats. The wiki editor uses the “atx”-style headers. Simply prefix your header text with the number of # characters to specify heading depth. For example: # Header 1, ## Header 2 and ### Header 3 will be progressively smaller headers. You may end your headers with any number of hashes


Markdown creates blockquotes email-style by prefixing each line with the >. This looks best if you decide to hard-wrap text and prefix each line with a > character, but Markdown supports just putting > before your paragraph.

Markdown supports both ordered and unordered lists. To create an ordered list, simply prefix each line with a number (any number will do — this is why the editor only uses one number.) To create an unordered list, you can prefix each line with *, + or -.

List items can contain multiple paragraphs, however each paragraph must be indented by at least 4 spaces or a tab.

Markdown wraps code blocks in pre-formatted tags to preserve indentation in your code blocks. To create a code block, indent the entire block by at least 4 spaces or one tab. Markdown will strip the extra indentation you’ve added to the code block.

Horizontal rules are created by placing three or more hyphens, asterisks or underscores on a line by themselves. Spaces are allowed between the hyphens, asterisks or underscores.

Markdown has two types of links: inline and reference. For both types of links, the text you want to display to the user is placed in square brackets. For example, if you want your link to display the text “GitHub”, you write [GitHub].

To create an inline link, create a set of parentheses immediately after the brackets and write your URL within the parentheses. (e.g., [GitHub](https://github.com/)). Relative paths are allowed in inline links.

To create a reference link, use two sets of square brackets. [[my internal link|internal-ref]] will link to the internal reference internal-ref.

Asterisks (*) and underscores (_) are treated as emphasis and are wrapped with an <em> tag, which usually displays as italics in most browsers. Double asterisks (**) or double underscores (__) are treated as bold using the <strong> tag. To create italic or bold text, simply wrap your words in single/double asterisks/underscores. For example, **My double emphasis text** becomes My double emphasis text, and *My single emphasis text* becomes My single emphasis text.

To create inline spans of code, simply wrap the code in backticks (`). Markdown will turn `myFunction` into myFunction.

Markdown image syntax looks a lot like the syntax for links; it is essentially the same syntax preceded by an exclamation point (!). For example, if you want to link to an image at https://github.com/unicorn.png with the alternate text My Unicorn, you would write ![My Unicorn](https://github.com/unicorn.png).

If you want to create a link that displays the actual URL, markdown allows you to quickly wrap the URL in < and > to do so. For example, the link https://github.com/ is easily produced by writing <https://github.com/>.





# NEUROTOXIC: GRIND THE VOID v3.0 – Codebase Overview

## Repository Files Overview
```text
.claude/skills/mega-lint-snapshot/scripts/format-report.mjs
.devin/wiki.json
.github/copilot-instructions.md
.jscpd.json
.jscpdignore
AGENTS.md
CLAUDE.md
README.md
eslint.config.js
package-lock.json
package.json
src/assets/rhythm_songs.json
src/utils/socialEngine.js
src/context/gameReducer.js
src/data/songs.js
src/hooks/useRhythmGameLogic.js
src/scenes/MainMenu.jsx
src/scenes/Overworld.jsx
src/scenes/PostGig.jsx
src/utils/AudioManager.js
src/utils/audioEngine.js
src/utils/economyEngine.js
src/utils/rhythmUtils.js
src/utils/socialEngine.js
tests/economyEngine.test.js
tests/gameReducer.test.js
tests/performance/contextBenchmark.test.jsx
tests/performance/rhythmUtils.bench.js
tests/rhythmUtils.test.js
tests/socialEngine.test.js
```

Purpose: This page serves as the canonical landing point for contributors to the NEUROTOXIC: GRIND THE VOID v3.0 codebase. It provides a high-level map from game concepts to implementation files, explains the core gameplay loop, and directs readers to specialized documentation for deep dives into individual subsystems.
Scope: This overview covers architectural patterns, scene flow, state management, and the relationship between major subsystems. For detailed implementation guidance within specific modules, consult the AGENTS.md files in each src/ subdirectory (see Project Structure). For system-level diagrams and data flow analysis, see docs/ARCHITECTURE.md. For scene transition rules and state machine documentation, see docs/STATE_TRANSITIONS.md.
Documentation Boundaries: This is a frontend-only single-page application with no backend, no API layer, no server-side rendering, and no multiplayer networking. All game state persists to localStorage via src/context/GameState.jsx (lines 256-288). Audio synthesis and playback happen entirely in the browser using Tone.js and the Web Audio API. Canvas rendering is handled by Pixi.js 8. The focus of this documentation is on why systems exist and how they interact, not exhaustive API reference material.
What is NEUROTOXIC?
NEUROTOXIC: GRIND THE VOID is a web-based roguelike tour manager combined with a 3-lane rhythm action game. The player manages a Death Grindcore band touring procedurally-generated venues across Germany. Gameplay alternates between strategic overworld decisions (route planning, resource management, event responses) and tactical rhythm performances (60fps Pixi.js note highway with frame-perfect timing).
Key Technologies:
 * React 19.2.4 + Vite 7.3.1: Component framework and build pipeline
 * Pixi.js 8.16.0: High-performance 2D canvas rendering at 60fps
 * Tone.js 15.1.22: Web Audio synthesis and scheduling
 * Tailwind CSS 4.1.18: Utility-first styling with brutalist aesthetic
 * Framer Motion 12.34.0: UI transitions and animation
> Critical Constraint: React, Vite, and Tailwind versions are pinned and must not be upgraded without coordinated migration work. See package.json (lines 29-31, 54, 56).
> 
Sources: README.md (lines 1-68), package.json (lines 21-31), CLAUDE.md (lines 1-68)
Gameplay Loop and Scene Flow
The game is structured as a finite state machine with nine discrete scenes. Scene transitions are initiated by dispatching ActionTypes.CHANGE_SCENE actions through src/context/GameState.jsx (lines 89-92) which calls changeScene(). The reducer handles scene changes at src/context/gameReducer.js (lines 54-56).
Scene Implementation Details
| Scene | File | Primary Hook/Logic | Key Responsibilities |
|---|---|---|---|
| INTRO | src/scenes/IntroVideo.jsx | N/A | Plays intro video, transitions to MENU |
| MENU | src/scenes/MainMenu.jsx (lines 15-214) | useAudioControl() | Audio bootstrap via audioManager.ensureAudioContext(), save loading via loadGame(), state reset via resetState() |
| OVERWORLD | src/scenes/Overworld.jsx (lines 18-335) | useTravelLogic() (565 lines) | Map navigation, travel execution, refuel/repair, event triggers, ambient audio resume |
| PREGIG | src/scenes/PreGig.jsx | N/A | Setlist selection (max 3 songs), gig modifiers (catering, promo, soundcheck), harmony validation |
| GIG | src/scenes/Gig.jsx | useRhythmGameLogic() (84 lines) | 3-lane rhythm game, Pixi rendering, audio playback, scoring, combo tracking |
| POSTGIG | src/scenes/PostGig.jsx (lines 18-427) | N/A | Financial breakdown (calculateGigFinancials()), social media post selection (resolvePost()), bankruptcy check |
| GAMEOVER | src/scenes/GameOver.jsx | N/A | Game-over screen, restart option |
| SETTINGS | src/scenes/Settings.jsx | N/A | Volume controls, CRT effect toggle, log level |
| CREDITS | src/scenes/Credits.jsx | N/A | Credits display |
Sources: src/context/gameReducer.js (lines 54-56), src/context/GameState.jsx (lines 89-92), src/scenes/Overworld.jsx (lines 18-335), src/scenes/PostGig.jsx (lines 18-427), src/utils/economyEngine.js (lines 314-430)
System Architecture Overview
The codebase follows a strict layered architecture with unidirectional dependencies: Presentation → Orchestration → State/Logic → Data. Reverse imports (e.g., utils importing from scenes) are prohibited and enforced via ESLint rules at eslint.config.js (lines 45-56).
Key Architectural Principles:
 * State Centralization: All game state flows through GameStateProvider at src/context/GameState.jsx (lines 59-508). Components access state via the useGameState() hook and dispatch typed actions from src/context/gameReducer.js (lines 24-46).
 * Pure Function Engines: Core game logic in src/utils/ consists of deterministic pure functions that take inputs and return outputs without side effects (e.g., calculateGigFinancials(), checkEvent(), calculateDailyUpdates()). This enables unit testing without mocks (see tests/economyEngine.test.js).
 * Side-Effect Isolation: Side effects are confined to three boundaries:
   * Audio: src/utils/AudioManager.js (lines 9-314) and src/utils/audio/ modules
   * Storage: src/utils/errorHandler.js (lines 90-111) safeStorageOperation() wrapper
   * Rendering: src/components/PixiStageController.js (lines 1-229) Pixi lifecycle
 * Hook Composition: Complex orchestration logic lives in custom hooks (e.g., useTravelLogic(), useRhythmGameLogic()). The rhythm game hook at src/hooks/useRhythmGameLogic.js (lines 13-84) composes five specialized sub-hooks from src/hooks/rhythmGame/ for separation of concerns.
Sources: src/context/GameState.jsx (lines 59-508), src/context/gameReducer.js (lines 24-46), src/utils/AudioManager.js (lines 9-314), src/hooks/useRhythmGameLogic.js (lines 13-84), eslint.config.js (lines 45-56)
Core Subsystems Quick Reference
This table maps high-level game systems to their primary implementation files and key entry-point functions. Use this as a jumping-off point when investigating specific features.
| Subsystem | Primary Files | Key Functions/Classes | Lines | Purpose |
|---|---|---|---|---|
| State Management | src/context/GameState.jsx
src/context/gameReducer.js
src/context/actionCreators.js | GameStateProvider
useGameState()
gameReducer()
ActionTypes | ~600 | Centralized state via React Context + useReducer. All state mutations flow through typed actions. |
| Audio System | src/utils/AudioManager.js
src/utils/audio/setup.js
src/utils/audio/playback.js
src/utils/audio/procedural.js | audioManager.init()
audioManager.startAmbient()
setupAudio()
startGigPlayback()
startMetalGenerator() | ~2,600 | Tone.js lifecycle, gig playback with 4-tier fallback (OGG → MIDI → procedural → silent), ambient music, SFX. |
| Rhythm Game | src/hooks/useRhythmGameLogic.js
src/hooks/rhythmGame/useRhythmGameLoop.js
src/hooks/rhythmGame/useRhythmGameScoring.js
src/utils/rhythmUtils.js | useRhythmGameLogic()
update() (game loop)
checkHit()
generateNotesForSong() | ~900 | 3-lane note highway, hit detection, combo tracking, timing synchronization. Orchestrated by 84-line coordinator composing 5 sub-hooks. |
| Pixi Rendering | src/components/PixiStageController.js
src/components/stage/NoteManager.js
src/components/stage/LaneManager.js | PixiStageController component
NoteManager class
LaneManager class | ~700 | Pixi.js Application lifecycle, 60fps ticker, sprite pool management, note rendering, lane visuals, crowd animations. |
| Economy | src/utils/economyEngine.js | calculateGigFinancials()
calculateTravelExpenses()
calculateFuelCost()
shouldTriggerBankruptcy() | 430 | Gig revenue/expense calculations, travel costs, fuel consumption, bankruptcy detection. |
| Event System | src/utils/eventEngine.js
src/data/events/index.js | checkEvent()
resolveChoice()
processOptions() | 295 | Random event selection with 5-tier prioritization, skill checks, effect application via delta system. |
| Travel & Map | src/hooks/useTravelLogic.js
src/utils/mapGenerator.js | useTravelLogic()
MapGenerator.generateMap() | 565 + 279 | Graph traversal, tick-based travel progression, fuel burn, day advancement, procedural map generation (~45 venues). |
| Social Media | src/utils/socialEngine.js | calculateViralityScore()
generatePostOptions()
resolvePost()
calculateSocialGrowth() | 150 | Post-gig viral mechanics, platform-specific follower growth, reputation decay. |
| Purchases | src/hooks/usePurchaseLogic.js
src/data/upgrades.js
src/data/hqItems.js | usePurchaseLogic()
handleBuy()
canAfford()
isItemOwned() | 415 | Upgrade purchases (VAN/GEAR/MERCH/PROMO), item ownership tracking, affordability checks. |
| Simulation | src/utils/simulationUtils.js | calculateDailyUpdates()
getGigModifiers()
calculateGigPhysics() | 230 | Daily living costs, harmony/mood drift mechanics, stamina decay, gig modifier effects. |
Sources: src/context/GameState.jsx (lines 59-508), src/utils/AudioManager.js (lines 9-314), src/hooks/useRhythmGameLogic.js (lines 13-84), src/utils/economyEngine.js (lines 1-459), src/utils/eventEngine.js (lines 1-295)
Project Structure and Navigation Guide
The repository is organized into functional modules with nested AGENTS.md files providing domain-specific guidance. When modifying code in a particular directory, always consult the local AGENTS.md first to understand constraints, patterns, and integration contracts.
Directory Structure
neurotoxic-game/
├── docs/                          # System-level documentation
│   ├── ARCHITECTURE.md            # Module relationships, data flow diagrams
│   ├── STATE_TRANSITIONS.md       # Scene state machine, transition rules
│   ├── CODING_STANDARDS.md        # JavaScript/React conventions
│   └── TAILWIND_V4_PATTERNS.md    # Tailwind v4 syntax migration guide
│
├── src/
│   ├── context/                   # State management (see src/context/AGENTS.md)
│   ├── hooks/                     # Custom React hooks (see src/hooks/AGENTS.md)
│   ├── scenes/                    # Game screens (see src/scenes/AGENTS.md)
│   ├── utils/                     # Pure functions + side-effect services (see src/utils/AGENTS.md)
│   ├── components/                # Game components (see src/components/AGENTS.md)
│   ├── ui/                        # Design system (see src/ui/AGENTS.md)
│   ├── data/                      # Static game data (see src/data/AGENTS.md)
│   └── assets/                    # Audio files and MIDI chart data
│
├── tests/                         # Unit tests (node:test + tsx)
├── e2e/                           # Playwright end-to-end tests
├── .claude/                       # Claude Code skills (28 custom workflows)
├── .github/                       # CI/CD workflows and AI agent instructions
├── package.json                   # Dependencies + scripts
├── vite.config.js                 # Vite build configuration
├── eslint.config.js               # ESLint flat config
├── tailwind.config.js             # Tailwind v4 theme
├── .nvmrc                         # Node.js 22.3.0+ requirement
└── AGENTS.md                      # Root routing to nested AGENTS.md files

Navigation Strategy for New Contributors
 * Start with the gameplay loop: Read src/scenes/Overworld.jsx, src/scenes/PreGig.jsx, src/scenes/Gig.jsx, and src/scenes/PostGig.jsx to understand the player experience.
 * Understand state flow: Read src/context/GameState.jsx to see how useGameState() provides state and dispatch helpers. Then read src/context/gameReducer.js to see how actions mutate state.
 * Inspect a subsystem: Pick an area of interest from the table above and read its primary files. For audio, start with src/utils/AudioManager.js. For rhythm, start with src/hooks/useRhythmGameLogic.js.
 * Consult AGENTS.md: Before modifying code, read the relevant AGENTS.md file in that directory for constraints around pure functions, testing expectations, and integration contracts.
 * Review tests: Most utility modules have corresponding test files in tests/. Reading tests clarifies expected behavior and edge cases.
Sources: AGENTS.md (lines 1-231), README.md (lines 1-68), package.json (lines 1-62)
State Management and Action Flow
All game state is managed by a single React Context provider at src/context/GameState.jsx (lines 59-508). Components consume state via the useGameState() hook (lines 518-533) and dispatch typed actions through action creators at src/context/actionCreators.js.
State Shape Overview
| Slice | Type | Key Fields | Purpose |
|---|---|---|---|
| player | Object | money, day, fame, location, currentNodeId, van.fuel, van.condition | Player resources, position, reputation |
| band | Object | members[], harmony, inventory, performance | Band composition, cohesion, gear |
| social | Object | instagram, tiktok, youtube, viral, recentPosts[] | Social media metrics |
| settings | Object | crtEnabled, logLevel | User preferences (persisted globally) |
| gameMap | Object | nodes{}, connections[] | Procedurally generated venue graph |
| currentGig | Object | name, capacity, price, pay, diff | Active gig context |
| setlist | Array | Song IDs or objects | Playlist for current gig |
| lastGigStats | Object | score, combo, misses, peakHype | Performance metrics from completed gig |
| activeEvent | Object | Event object or null | Current blocking event (modal) |
| toasts | Array | Toast notification objects | Temporary UI messages |
| gigModifiers | Object | catering, promo, soundcheck, etc. | Pre-gig buffs/purchases |
State Invariants (enforced by reducer):
 * player.money >= 0 (clamped at src/context/gameReducer.js lines 70-73)
 * band.harmony range 1-100 (clamped at src/context/gameReducer.js lines 90-92)
 * Scene must be a valid string (enforced at src/context/gameReducer.js lines 222-232)
Action Dispatch Pattern (Example)
Applying gig earnings in src/scenes/PostGig.jsx (lines 120-123):
 * Scene calls updatePlayer({ money: newMoney, fame: player.fame + fameGain })
 * This dispatches createUpdatePlayerAction() from src/context/actionCreators.js
 * Reducer handles ActionTypes.UPDATE_PLAYER at src/context/gameReducer.js (lines 66-76)
 * Money is clamped via Math.max(0, mergedPlayer.money) at line 72
 * New state returned, components re-render
Audio System Architecture
The audio subsystem spans ~2,600 lines across 7 files and provides:
 * Ambient music (MIDI synthesis or OGG buffers)
 * Gig playback (4-tier fallback: OGG excerpt → MIDI → procedural → silent)
 * Sound effects (hit, miss, travel, cash, menu)
 * Volume control (music and SFX sliders)
Key Entry Points:
 * Audio Bootstrap: src/scenes/MainMenu.jsx (line 82) calls audioManager.ensureAudioContext() after user gesture.
 * Ambient Music: src/scenes/Overworld.jsx (line 82) calls audioManager.resumeMusic() which starts ambient playback.
 * Gig Playback: src/hooks/rhythmGame/useRhythmGameAudio.js orchestrates gig audio via startGigPlayback().
 * Sound Effects: Components call audioManager.playSFX('hit') which routes to the SFX pool.
Fallback Chain
Implemented in src/utils/audio/playback.js (lines 1-582):
 * Try loading OGG buffer from src/assets/ (fastest, best quality)
 * Fall back to MIDI file playback via Tone.js (good quality, no files needed if embedded)
 * Fall back to procedural synthesis via src/utils/audio/procedural.js (lines 1-813)
 * Silent mode if all fail (visual-only rhythm game)
Rhythm Game Implementation
The rhythm game is a 3-lane note highway rendered at 60fps via Pixi.js. The implementation is decomposed into 5 specialized sub-hooks orchestrated by a single 84-line coordinator at src/hooks/useRhythmGameLogic.js (lines 13-84).
Data Flow:
 * Initialization: useRhythmGameLogic() receives context from useGameState().
 * Note Generation: parseSongNotes() in src/utils/rhythmUtils.js reads from src/assets/rhythm_songs.json and produces note objects.
 * Game Loop: useRhythmGameLoop() provides an update(deltaTime) function called each frame by the Pixi ticker.
 * Input Handling: useRhythmGameInput() normalizes keyboard and touch events into registerInput(laneIndex) calls.
 * Hit Detection: useRhythmGameScoring() calls checkHit() using binary search for O(log n + k) complexity.
 * Rendering: src/components/PixiStageController.js manages Pixi Application lifecycle; Stage managers handle sprites.
 * Timing Source: Audio is authoritative. AudioContext.currentTime drives synchronization.
Testing and Quality Assurance
The project uses Node.js built-in node:test module (no Jest) with tsx for ESM transpilation. Run tests via npm run test.
Critical Test Files
| Test File | Lines | Coverage | Purpose |
|---|---|---|---|
| tests/economyEngine.test.js | 459 | calculateGigFinancials(), calculateTravelExpenses(), shouldTriggerBankruptcy() | Verify financial calculations, fame scaling, modifier effects |
| tests/eventEngine.test.js | ~300 | checkEvent(), resolveChoice(), skill checks | Event selection algorithm, outcome resolution |
| tests/rhythmUtils.test.js | 312 | checkHit(), calculateTimeFromTicks(), tempo map | Hit detection binary search, MIDI timing |
| tests/socialEngine.test.js | 312 | calculateViralityScore(), resolvePost() | Viral mechanics, platform multipliers |
| tests/gameReducer.test.js | 377 | All ActionTypes handlers | State mutations, clamping, invariants |
| tests/goldenPath.test.js | ~200 | Full scene flow | Integration test: MENU → OVERWORLD → PREGIG → GIG → POSTGIG |
Testing Pure Functions: Most src/utils/ modules export deterministic pure functions. Tests use simple assert patterns without mocks.
CI/CD: GitHub Actions workflows run on push/PR (deploy.yml, super-linter.yml, lint-fix-preview.yml).
Getting Started Checklist
Prerequisites: Node.js ≥ 22.3.0 (run nvm use), npm.
Setup Steps:
 * git clone https://github.com/DaFum/neurotoxic-game
 * npm install
 * npm run dev (opens at http://localhost:5173)
 * npm run test
 * npm run build (output to dist/)
Key Commands:
npm run dev        # Vite dev server (HMR enabled)
npm run build      # Production build to dist/
npm run preview    # Preview production build locally
npm run test       # Node test runner with tsx
npm run test:e2e   # Playwright end-to-end tests
npm run lint       # ESLint
npm run lint:fix   # Auto-fix lint issues
npm run format     # Prettier --write .

Further Reading
 * docs/ARCHITECTURE.md: Detailed system diagrams, module relationships, dependency analysis
 * docs/STATE_TRANSITIONS.md: State machine rules, scene transition contracts
 * docs/CODING_STANDARDS.md: JavaScript/React conventions, naming patterns
 * docs/TAILWIND_V4_PATTERNS.md: Tailwind v4 syntax migration guide
 * .github/copilot-instructions.md: AI assistant guidance with code style rules
 * CLAUDE.md: Claude-specific instructions and quick reference
 * Nested AGENTS.md files: Domain-specific rules in each src/*/AGENTS.md
> For questions or contributions, refer to the appropriate AGENTS.md file for the module you're working on. The root AGENTS.md acts as a router to specialized guidance.
> 