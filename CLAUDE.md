# Simple Quest Board - Foundry VTT Module

## Project Overview

**Simple Quest Board** is a Foundry VTT module (v14.x+) that provides an editable quest board for Game Masters (GMs), visible to players. It features socket-based GM→Player notifications, drag & drop support, and a modern RPG-themed UI design system with WCAG-adjusted contrast.

**Module ID:** `simple-quest-board`  
**Version:** 1.0.0-beta.8  
**License:** MIT

---

## Architecture Overview

### Core Application Pattern

The module extends `HandlebarsApplicationMixin(ApplicationV2)` from Foundry's API. There is **no constructor override** — state lives in private class fields, rendering is driven by `_prepareContext()` / `_onRender()`, and interactive elements are wired either through `DEFAULT_OPTIONS.actions` (static handlers, bound to the app instance by ApplicationV2) or direct listeners registered in `_onRender()`.

```javascript
class QuestBoardApp extends HandlebarsApplicationMixin(ApplicationV2) {
    // Private state (instance fields)
    #currentStatusFilter = "all";
    #currentCategoryFilter = "all";
    #searchQuery = "";
    #draggedCardId = null;
    #collapsedQuests = [];        // string IDs, normalized via String()
    #searchDebounce = null;
    #pendingSearchFocus = false;

    static DEFAULT_OPTIONS = {
        id: "simple-quest-board",
        window: { title: "Quadro de Missões", resizable: true },
        position: { width: 700, height: 620 },
        actions: {
            addQuest: QuestBoardApp.#onAddQuest,
            deleteQuest: QuestBoardApp.#onDeleteQuest,
            shareQuest: QuestBoardApp.#onShareQuest,
            pickImage: QuestBoardApp.#onPickImage,
            addReward: QuestBoardApp.#onAddReward,
            removeReward: QuestBoardApp.#onRemoveReward,
            addContratant: QuestBoardApp.#onAddContratant,
            removeContratant: QuestBoardApp.#onRemoveContratant,
            addTask: QuestBoardApp.#onAddTask,
            removeTask: QuestBoardApp.#onRemoveTask
        }
    };

    static PARTS = { main: { template: "modules/simple-quest-board/templates/quest-board.hbs" } };

    static open() { /* reuse instance via foundry.applications.instances or render new */ }
    static refreshAll() { /* force-render every open QuestBoardApp instance */ }
}
```

> **Note:** static action handlers call `this.saveStateFromDOM()` — ApplicationV2 binds handlers to the app instance, so `this` is the instance (not the class).

### File Structure

```
simple-quest-board/
├── module.json                       # Manifest (versioned release URLs for beta installs)
├── scripts/
│   └── quest-board.js                # QuestBoardApp class + hooks (~830 lines)
├── styles/
│   └── quest-board.css               # Design tokens + component styles (~1330 lines)
├── templates/
│   ├── quest-board.hbs               # Main app (GM editor + player view)
│   ├── quest-chat-card.hbs           # Shared quest card in chat
│   └── quest-notification.hbs        # GM update notification in chat
├── packs/
│   └── quest-board-macros/           # Compendium (binary LevelDB)
├── docs/
│   ├── CHANGELOG.md
│   ├── archive/                      # Historical release notes
│   └── ...                           # Feature docs
└── CLAUDE.md                         # This file
```

---

## Key Components

### Quest Data Model (persisted in `game.settings` key `quests`)

```javascript
{
    id: string,                // foundry.utils.randomID()
    title: string,
    description: string,       // plain text, enriched at render time
    category: 'main' | 'side' | 'character',   // defaults to 'side'
    status: 'available' | 'in_progress' | 'completed',
    img: string,               // image path or ""
    contratants: Array<{name, img, uuid}>,   // NPC patrons (drop from Actors)
    tasks: Array<{text, completed}>,         // checklist objectives
    rewards: Array<{type, text, img?, uuid?}>, // types: coins | item | consumable
    acceptedBy: string         // player name who accepted (badge display)
}
```

A second world setting, `collapsedQuests`, stores an **array of string quest IDs** (collapse state). All ID comparisons must normalize with `String()` — quest IDs may be numbers, DOM `dataset` values are strings.

### Quest Categories (`QUEST_CATEGORIES`)

| Category | Label | Icon |
|----------|-------|------|
| `main` | Quest Principal | `fas fa-crown` |
| `side` | Sub Quest | `fas fa-scroll` |
| `character` | Quest de Personagem | `fas fa-user-shield` |

### Reward Types (`REWARD_TYPES`)

| Type | Label | Icon |
|------|-------|------|
| `coins` | Moedas | `fas fa-coins` |
| `item` | Item | `fas fa-shield-halved` |
| `consumable` | Consumível | `fas fa-flask` |

### Quick Quest Templates (`QUICK_TEMPLATES`)

Four presets (exploration, combat, social, investigation) offered in the "Nova Missão" DialogV2 prompt via `generateQuestFromTemplate()`.

---

## Rendering & Lifecycle

### `_prepareContext(_options)`

1. Reloads `#collapsedQuests` from settings (normalized with `.map(String)`).
2. Filters quests by status/category/search.
3. Builds each quest's render context: computed `category`, `categoryLabel`, `categoryIcon`, `enrichedDescription` (via `TextEditor.enrichHTML(..., { async: true, secrets: game.user.isGM })` — secrets allowed here because this is the GM's own editor view), mapped `rewards` with icons, `isCollapsed` (drives the template's `is-collapsed` class), `showGMInputs` (`game.user.isGM && !isCollapsed` — the single flag that switches the header between GM inputs and player-style view; never nest `{{#if}}`/`{{#unless}}` in the template for this), `completedTasksCount`, `progressPercent`, and `isAvailable/isInProgress/isCompleted`.
4. Returns `{ isGM, quests, currentStatusFilter, currentCategoryFilter, searchQuery, collapsedQuests }`.

### `_onRender(context, options)`

- **All users:** accept-quest button listener; search input with **200 ms debounce** + focus/caret restoration after re-render (`#pendingSearchFocus`); status/category filter change listeners.
- **GM only** (guarded by `if (!game.user.isGM) return;`): input `blur` → `saveStateFromDOM()`; status select change → `updateQuestStatus()`; collapse/expand toggle (Set-deduplicated, string-normalized IDs — **no manual class manipulation**, the re-render driven by the `updateSetting` hook applies `is-collapsed` from the template); reward/giver dropzones (Actor/Item drops via `fromUuid`); card drag & drop reordering (`dragstart`/`dragend`/`dragover`/`drop`, collapsed cards `preventDefault` on dragstart).

### `saveStateFromDOM()`

Reads title/category/description/img/tasks from the DOM back into a deepClone of the settings array and persists it. Called before any destructive/static action (add, delete, share, image pick, drop, status change, collapse toggle) so pending edits are never lost.

### Global Hooks (`Hooks.once("init")` and below)

- Registers settings `quests` and `collapsedQuests` (both world-scoped arrays).
- Exposes `QuestBoardApp` on `game.modules.get("simple-quest-board")` (used by the auto-created macro).
- **Socket handler** for channel `module.simple-quest-board`: GM-only; ignores messages where `data.userId === game.user.id` (prevents duplicates/spoofing between GMs). Handles `requestUpdateStatus` (player → GM) and `notifyManualUpdate` (GM → GM, re-broadcasts the notification).
- **`updateSetting` hook:** re-renders open boards when `quests` or `collapsedQuests` change.
- **`ready` hook (GM):** auto-creates the "Abrir Quadro de Missões" macro in the `quest-board-macros` compendium if missing.

---

## Socket Notifications

Channel: **`module.simple-quest-board`** (not `system.*`).

Payloads:

```javascript
// Player → GM (accept quest)
{ action: "requestUpdateStatus", userId, questId, newStatus, acceptedBy }
// GM → broadcast (manual status change notification)
{ action: "notifyManualUpdate", userId, quest, updatedBy, changes }
```

- `_onGMNotify(quest, updatedBy, changes)` renders `quest-notification.hbs` and posts it to chat. **Always enriches with `secrets: false`** — this content is broadcast to all players and must never leak GM secret text.
- `postChatNotification(quest, bannerTitle)` renders `quest-chat-card.hbs` (used by share + status changes), also `secrets: false`.
- Player status changes require an active GM online (`hasActiveGM` check) and are relayed through the GM.

---

## Design System (`styles/quest-board.css`)

### CSS Variables (verified current values, WCAG-adjusted in beta.3)

```css
:root {
    --primary: #5D4E37;  --primary-light: #8B7A61;  --primary-dark: #3D3223;
    --secondary: #0F9B8A; --secondary-light: #1AB5A8; --secondary-dark: #0D7A6D;

    /* Status */
    --status-available: #10B981; --status-in-progress: #3B82F6;
    --status-completed: #10B981; --status-failed: #EF4444;

    /* Category */
    --cat-main: #F59E0B; --cat-side: #94A3B8; --cat-character: #8B5CF6;

    /* Surfaces (dark RPG theme) */
    --bg-dark: #1a1614; --bg-darker: #151210; --bg-light: #2B241C;
    --bg-glass: rgba(255, 250, 240, 0.7);

    /* Text — inverted for legibility on dark surfaces (~13:1 / ~6:1) */
    --text-primary: #F5F1EB; --text-secondary: #B7AA9C; --text-muted: #9A8F7E;

    /* Spacing: --spacing-xs/sm/md/lg/xl = 4/8/12/16/24px */
    /* Radius: --radius-sm/md/lg/xl/full = 4/8/12/16/9999px */
    /* Transitions: --transition-fast/base/slow = 0.15s/0.25s/0.35s ease */
}
```

There is **no `.glass-panel` class** — glass effects use the `--bg-glass` tokens directly.

⚠️ **Decorative pseudo-elements require `pointer-events: none`:** the `.quest-card` overlays (`::before` stripe, `:hover::after` glow) cover the entire card — without it they intercept every click/focus on inputs and buttons (CSS masks affect painting only, NOT hit-testing). This broke all card interaction in beta.6 testing; fixed in beta.7.

⚠️ **Scroll requires the full ApplicationV2 flex chain:** Foundry renders PARTS inside a `[data-application-part]` wrapper that is NOT flex by default — `height: 100%` on the board container resolves to `auto` without it. The working chain (beta.8): `.window-content` → `[data-application-part]` → `.quest-board-container` → `.quest-list`, each with `flex: 1; min-height: 0`. The PARTS `main` also declares `scrollable: [".quest-list"]` so Foundry preserves scroll position across re-renders. Never reintroduce a fixed `max-height` on the list.

### Collapse mechanics

`quest-board.hbs` renders `is-collapsed` on `.quest-card` when `this.isCollapsed`; CSS (`.quest-card.is-collapsed ...`) hides `.quest-body`, `.quest-header-inputs`, `.quest-header-actions` and shrinks padding. The wrapper carrying editable GM inputs only gets `quest-header-inputs` when `showGMInputs` (GM **and** not collapsed). ⚠️ The GM-only chrome block (`{{#if ../isGM}}` for the collapse button + drag handle) must be closed **before** `.quest-header` opens — an unclosed block here silently breaks the whole template ("unless doesn't match if" / mismatched `{{else}}`).

---

## Templates & Handlebars

- `{{eq a b}}` equality helper is **provided by Foundry VTT core** — the module registers no custom helpers.
- Scoping: `{{../isGM}}` inside `{{#each quests}}`; `this.` for current quest.
- `{{{this.enrichedDescription}}}` is triple-brace (trusted HTML, enriched server-side).
- Chat templates' root elements are `simple-quest-board chat-card` / `simple-quest-notification chat-card` — they must **not** carry the `quest-card` class (board styles would leak into chat). CSS selector for chat cards: `.simple-quest-board.chat-card, .simple-quest-notification.chat-card`.

---

## Development Workflow

### Building the Module

Create a ZIP with `module.json` at the root, plus `scripts/`, `styles/`, `templates/`, `packs/`. Upload it as a GitHub release asset named `simple-quest-board.zip` on tag `v1.0.0-beta.N`, and upload `module.json` itself as a second release asset (the manifest URL in `module.json` points at the versioned release path because **all releases are prereleases**, so `/releases/latest/` returns 404).

### Testing Checklist

- [ ] Board opens without console errors (F12 → Console)
- [ ] Filters work (status, category, search — with debounce and focus retained)
- [ ] Collapse/expand persists across reopens; collapsed cards hide inputs correctly
- [ ] Drag & drop reorder works for GMs; collapsed cards are not draggable
- [ ] Compendium Actor/Item drops land on giver/reward dropzones
- [ ] Player accept → GM receives → chat notification appears for everyone (no secrets leaked)
- [ ] Share quest posts the chat card with current (saved) values
- [ ] State persists after closing/reopening the board

### Commit Convention

Conventional Commits in Portuguese are the norm (`feat:`, `fix:`, `fix(ui):`, `chore(release):`). **Do not add attribution/co-author lines to commit messages or PR descriptions.**

---

## Troubleshooting Guide

### "Módulo não carrega"

1. Foundry must be v14.x or higher (`compatibility.minimum: 14`).
2. Check the console for errors; clear image/CSS cache (Settings → General).
3. Validate `module.json` JSON and that the versioned manifest/download URLs exist for the current tag.

### "Erro ao conectar sockets"

- Verify `"socket": true` in `module.json` and restart Foundry after install/update.
- Player actions require an active GM online.

### Cards not updating after editing

- Edits persist on `blur` or before any action via `saveStateFromDOM()` (never `_onSubmit` — that method does not exist).
- The `updateSetting` hook re-renders open boards on `quests`/`collapsedQuests` changes.

---

## Common Development Patterns

### Adding a New Quest Category

1. Extend `QUEST_CATEGORIES` in `quest-board.js`.
2. Add CSS: `.quest-card.category-{name}` and category tag colors.
3. Add the `<option>` in the category select in `quest-board.hbs` (GM + player filters).

### Adding a New Reward Type

1. Extend `REWARD_TYPES` in `quest-board.js`.
2. Add `.reward-type-{name}` badge styling in CSS.
3. Add the option in the reward dialog in `#onAddReward`.

### Macros

The "Abrir Quadro de Missões" macro is auto-created in the `quest-board-macros` compendium on `ready` (GM) if missing — it calls `game.modules.get("simple-quest-board").QuestBoardApp.open()`. If the compendium is locked (`pack.locked` — Foundry v14 refuses document creation in locked packs), the macro is created **in the world** instead (once, flagged `simple-quest-board.autoCreated`). The whole block is wrapped in `try/catch` — never let it surface as an unhandled promise rejection. Never commit the pack's `LOCK` file (LevelDB/runtime artifact; gitignored via `packs/**/LOCK`).

---

## Feature Roadmap

### Phase 2 (Planning)
- [ ] Quest difficulty/rating system
- [ ] Completed quests history tracking
- [ ] JSON export/import for backup
- [ ] Input validation (max chars, required fields)

### Phase 3 (Long-term)
- [ ] Favorite quests collection
- [ ] Reputation system per category
- [ ] Native D&D 3.5e integration
- [ ] Import quests from other modules

---

## Repository Links

- **GitHub Repo:** https://github.com/paulocunhadev/simple-quest-board
- **Releases:** https://github.com/paulocunhadev/simple-quest-board/releases
- **Issues:** https://github.com/paulocunhadev/simple-quest-board/issues

---

**Simple Quest Board v1.0.0-beta.8** — *"Simples, elegante e poderoso"* 🎲  
**Compatible com:** Foundry VTT v14.x+  
**Developer:** Paulo Brancalhão Cunha