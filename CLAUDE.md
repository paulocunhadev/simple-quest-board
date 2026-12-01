# Simple Quest Board - Foundry VTT Module

## Project Overview

**Simple Quest Board** is a Foundry VTT module (v14.x+) that provides an editable quest board for Game Masters (GMs) visible to players. It features WebSocket-based GM→Player notifications, drag & drop support, and a modern glassmorphism UI design system.

**Namespace:** `simple-quest-board`  
**Module ID:** `simple-quest-board`  
**Version:** 1.0.0-beta.2

---

## Architecture Overview

### Core Application Pattern

The module extends `HandlebarsApplicationMixin(ApplicationV2)` from Foundry's API:

```javascript
class QuestBoardApp extends HandlebarsApplicationMixin(ApplicationV2) {
    // Private state
    #currentStatusFilter = "all";
    #currentCategoryFilter = "all";
    #searchQuery = "";
    #draggedCardId = null;
    #collapsedQuests = [];
    
    // Constructor and initialization
    constructor(options = {}) {
        super(options);
        this.#setupEventListeners();
    }
}
```

### File Structure

```
simple-quest-board/
├── module.json              # Module metadata and manifest URL
├── scripts/
│   └── quest-board.js       # Main application logic (~800 lines)
├── styles/
│   └── quest-board.css      # CSS with glassmorphism design system
├── templates/
│   └── quest-board.hbs      # Handlebars template for quest board
├── packs/
│   └── quest-board-macros/  # Compendium of macros (binary)
└── docs/                    # Documentation folder
    └── CHANGELOG.md         # Version history
```

---

## Key Components

### Quest Data Model

Each quest object contains:

```javascript
{
    id: string,                // Unique identifier
    title: string,             // Quest title (editable by GM)
    description: string,       // Quest details (enriched with HTML)
    category: 'main' | 'side' | 'character',  // Quest type
    status: 'available' | 'in_progress' | 'completed',
    img?: string,              // Optional quest image path
    contratants: Array<{id, name, img}>,  // NPC patrons
    tasks: Array<{text, completed}>,     // Checklist objectives
    rewards: Array<{type, text, icon, img}>,  // Rewards with types (coins, item, consumable)
    progressPercent: number,   // Calculated from task completion
    acceptedBy?: string        // Player who accepted (for badge display)
}
```

### Quest Categories

| Category | Label | Icon | Description |
|----------|-------|------|-------------|
| `main` | Quest Principal | `fas fa-crown` | Main quest line |
| `side` | Sub Quest | `fas fa-scroll` | Side quest / optional |
| `character` | Quest de Personagem | `fas fa-user-shield` | Character-specific quest |

### Reward Types

| Type | Label | Icon | Description |
|------|-------|------|-------------|
| `coins` | Moedas | `fas fa-coins` | Currency rewards |
| `item` | Item | `fas fa-shield-halved` | Equipment/gear |
| `consumable` | Consumível | `fas fa-flask` | Potions/consumables |

---

## Development Workflow

### Building the Module

The module is built manually. Create a ZIP containing:

```bash
# Required files
module.json
scripts/quest-board.js
styles/quest-board.css
templates/quest-board.hbs
packs/quest-board-macros/*  # Include compendium binaries
```

### Testing Checklist

Before committing changes, verify:

- [ ] Quest board opens without console errors (F12 → Console tab)
- [ ] All quest filters work (status, category, search)
- [ ] Drag & drop reordering works for GMs
- [ ] Drag & drop from compendium works
- [ ] Socket notifications appear in chat for players
- [ ] State persists after closing/reopening the board
- [ ] CSS transitions/animations don't cause layout shifts
- [ ] Works in both Foundry dark and light themes

### Common Git Commands

```bash
# View changes in quest board
git diff scripts/quest-board.js styles/quest-board.css templates/quest-board.hbs

# Check git status before committing
git status

# Typical commit message for feature additions
"feat: Implementar [feature name]

- Breve descrição do que foi implementado
- Lista de mudanças principais
- Impacto nas funcionalidades existentes

Co-Authored-By: Paulo Brancalhão Cunha <noreply@anthropic.com>"
```

---

## Key Code Sections Explained

### Quest Rendering Context (`quest-board.js`, ~145-183)

The `_getRenderContext()` method prepares data for Handlebars rendering:

```javascript
_getRenderContext() {
    const quests = game.settings.get("simple-quest-board", "quests") || [];
    
    const enrichedDescription = (q) => {
        // Converts plain text to rich HTML with auto-linking, bullet points
        return findwindow('Game').game.systems?.richText ? 
            new RichText(q.description).render() : q.description;
    };
    
    const questsArray = quests.map((q, index) => ({
        ...q,
        // Computed properties
        category: q.category || "side",
        categoryLabel: QUEST_CATEGORIES[q.category]?.label || "Sub Quest",
        categoryIcon: QUEST_CATEGORIES[q.category]?.icon,
        enrichedDescription: enrichedDescription(q),
        rewards: (q.rewards || []).map(r => ({...r, icon: REWARD_TYPES[r.type]?.icon || "fas fa-gift"})),
        isGM: game.user.isGM,  // Template can show/hide GM-only controls
        isAvailable: q.status === "available",
        isInProgress: q.status === "in_progress",
        isCompleted: q.status === "completed",
        completedTasksCount: (q.tasks?.filter(t => t.completed)?.length || 0),
        progressPercent: Math.round((completedTasksCount / (q.tasks?.length || 1)) * 100)
    }));
    
    return {
        isGM: game.user.isGM,
        quests: questsArray,
        currentStatusFilter: this.#currentStatusFilter,
        currentCategoryFilter: this.#currentCategoryFilter,
        searchQuery: this.#searchQuery,
        collapsedQuests: this.#collapsedQuests  // For expand/collapse feature
    };
}
```

### State Persistence (`quest-board.js`, ~670-710)

The expand/collapse feature persists quest states in `game.settings`:

```javascript
// Toggle collapse/expand handler
this.element.querySelectorAll(".btn-collapse-expand").forEach(btn => {
    btn.addEventListener("click", async (e) => {
        e.preventDefault();
        const questId = btn.dataset.id || btn.closest(".quest-card")?.dataset.id;
        
        await this.saveStateFromDOM();  // Save current inputs first
        
        const card = document.querySelector(`.quest-card[data-id="${questId}"]`);
        const wasCollapsed = card.classList.contains("is-collapsed");
        
        if (wasCollapsed) {
            card.classList.remove("is-collapsed");
            this.#collapsedQuests = this.#collapsedQuests.filter(id => id !== questId);
        } else {
            card.classList.add("is-collapsed");
            this.#collapsedQuests.push(questId);
        }
        
        await game.settings.set("simple-quest-board", "collapsedQuests", this.#collapsedQuests);
    });
});

// Load collapsed quests on startup (GM only)
const savedCollapsed = game.settings.get("simple-quest-board", "collapsedQuests") || [];
if (savedCollapsed.length > 0 && game.user.isGM) {
    const currentQuests = foundry.utils.deepClone(game.settings.get("simple-quest-board", "quests") || []);
    currentQuests.forEach(q => {
        if (savedCollapsed.includes(q.id)) {
            const card = document.querySelector(`.quest-card[data-id="${q.id}"]`);
            if (card) card.classList.add("is-collapsed");
        }
    });
}
```

### Drag & Drop Reordering (`quest-board.js`, ~695-780)

Cards can be reordered by dragging between them:

```javascript
// Track dragged card
#draggedCardId = null;

// Card drag handlers
this.element.querySelectorAll(".quest-card").forEach(card => {
    card.addEventListener("dragstart", (e) => {
        // Don't drag collapsed cards
        if (card.classList.contains("is-collapsed")) return;
        
        const questId = card.dataset.id;
        this.#draggedCardId = questId;
        e.dataTransfer.effectAllowed = "move";
    });
    
    card.addEventListener("dragover", (e) => {
        if (!this.#draggedCardId) return;
        
        const targetQuestId = card.dataset.id;
        const sourceIndex = this.getQuestIndex(this.#draggedCardId);
        const targetIndex = this.getQuestIndex(targetQuestId);
        
        if (sourceIndex !== null && targetIndex !== null && 
            Math.abs(sourceIndex - targetIndex) <= 1) {
            
            e.preventDefault();
            e.dataTransfer.dropEffect = "move";
            
            // Reorder quests in array
            const quests = game.settings.get("simple-quest-board", "quests") || [];
            const [draggedQuest] = quests.splice(sourceIndex, 1);
            quests.splice(targetIndex, 0, draggedQuest);
            
            game.settings.set("simple-quest-board", "quests", quests);
        }
    });
});

// Save drag state to settings (optional, for persistence)
async saveStateFromDOM() {
    if (!game.user.isGM) return;
    
    const currentQuests = foundry.utils.deepClone(game.settings.get("simple-quest-board", "quests") || []);
    
    currentQuests.forEach(quest => {
        // Find matching card and read input values
        const card = document.querySelector(`.quest-card[data-id="${quest.id}"]`);
        
        const titleInput = card?.querySelector(".title-input");
        if (titleInput) quest.title = titleInput.value;
        
        const descInput = card?.querySelector(".desc-input");
        if (descInput) quest.description = descInput.value;
        
        // ... save other fields
    });
    
    game.settings.set("simple-quest-board", "quests", currentQuests);
}
```

---

## Design System

### CSS Variables (`styles/quest-board.css`)

```css
:root {
    /* Core Colors */
    --primary: #5D4E39;          /* Warm brown for main actions */
    --secondary: #8B6F47;        /* Lighter brown for hover states */
    --success: #2d6e32;           /* Green for completed status */
    --warning: #b8860b;           /* Gold for pending rewards badge */
    --danger: #c41e3a;            /* Red for delete actions */
    
    /* Status Colors */
    --status-available: #5D4E39;
    --status-in_progress: #f39c12;
    --status-completed: #2d6e32;
    
    /* UI Elements */
    --border-radius-sm: 8px;
    --border-radius-md: 12px;
    --border-radius-lg: 16px;
    --transition-fast: 0.2s ease-out;
    --transition-normal: 0.3s ease-in-out;
    
    /* Spacing */
    --spacing-xs: 4px;
    --spacing-sm: 8px;
    --spacing-md: 16px;
    --spacing-lg: 24px;
}

/* Glassmorphism effects */
.glass-panel {
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(8px);
    border: 1px solid rgba(255, 255, 255, 0.2);
}
```

### Animation Keyframes

```css
/* Progress bar shine effect */
@keyframes shine-effect {
    0% { background-position: -200% center; }
    100% { background-position: 200% center; }
}

.quest-progress-container .progress-bar-fill {
    animation: shine-effect 3s ease-in-out infinite;
}

/* Fade in for card entrance */
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
}

.quest-card {
    animation: fadeIn var(--transition-normal);
}
```

---

## WebSocket Notifications (Feature 1.3)

The module supports GM→Player notifications via Foundry's socket system:

```javascript
// In _onUpdate() method
async notifyPlayers(questId, type, message) {
    if (!game.user.isGM || !this.options.socket) return;
    
    await game.socket.emit("system.simple-quest-board", {
        questId,
        type,  // "accepted", "completed"
        message: `Missão "${message.title}" foi ${type}!`
    });
}

// Player receives notification and shows in chat
_game.on("socketEvent|simple-quest-board", (data) => {
    ChatMessage.create({
        speaker: { actor: game.user.character.id },
        content: `<b>${data.message}</b>`,
        whisper: [game.user.object.id]
    });
});
```

---

## Template Sections (`templates/quest-board.hbs`)

### Quest Card Structure

Each quest card has these sections:

1. **Quest Header** - Title, category/status tags, GM actions
2. **Progress Bar** - Visual task completion indicator
3. **Quest Body** (only for GM):
   - Image picker row
   - Giver/contractor dropzone
   - Description textarea
   - Tasks checklist with add/remove buttons
   - Rewards dropzone with type badges

### Handlebars Helpers Used

- `{{#if condition}}` - Conditional rendering
- `{{#each array}}` - Iteration over quest lists
- `{{this.property}}` - Current iteration context
- `{{../isGM}}` - Parent template scope (GM vs player)
- `{{eq value 'string'}}` - Equality comparison
- `{{{ this.enrichedDescription }}}` - Unescaped HTML

---

## Troubleshooting Guide

### "Module não carrega"

1. Check Foundry version is v14.x or higher
2. Open console (F12) and check for errors
3. Clear cache: Settings → General → Clear Image Cache / CSS Cache
4. Verify `module.json` exists and has valid JSON

### "Erro ao conectar sockets"

- Socket only works as GM
- Verify `socket: true` in `module.json`
- Restart Foundry after installing/updating module

### Cards not updating after editing

- Check if state is being saved to `game.settings`
- Try triggering manual refresh by closing/reopening the board
- Verify input field values are being read correctly in `_onSubmit()`

---

## Common Development Patterns

### Adding New Quest Type

1. Update `QUEST_CATEGORIES` constant in `quest-board.js`
2. Add corresponding CSS class for styling: `.quest-card.category-{name}`
3. Update template if needed (e.g., add new dropdown option)

### Adding New Reward Type

1. Update `REWARD_TYPES` constant
2. Add badge styling: `.reward-type-{type}`
3. Consider adding dropzone handler for that type

### Creating a Macro Shortcut

Create file: `packs/quest-board-macros/MANIFEST-00000x/MACRO.openQuestBoard.json`

```json
{
    "name": "Abrir Quadro de Missões",
    "type": "macro",
    "content": "!qboard"  // Or whatever command opens the board
}
```

---

## Feature Roadmap

### Phase 2 (In Progress)
- [ ] Quest difficulty/rating system
- [ ] Completed quests history tracking
- [ ] JSON export/import for backup
- [ ] Input validation (max chars, required fields)

### Phase 3 (Planning)
- [ ] Favorite quests collection
- [ ] Reputation system per category
- [ ] Native D&D 3.5e integration
- [ ] Import quests from other modules

---

## Repository Links

- **GitHub Repo:** https://github.com/paulocunhadev/simple-quest-board
- **Releases Page:** https://github.com/paulocunhadev/releases/tag/v1.0.0-beta.2
- **Issues:** https://github.com/paulocunhadev/simple-quest-board/issues

---

## License

This project is licensed under the MIT License.

---

**Simple Quest Board v1.0.0-beta.2** - *"Simples, elegante e poderoso"* 🎲  
**Compatible com:** Foundry VTT v14.x+  
**Namespace:** `simple-quest-board`  
**Developer:** Paulo Brancalhão Cunha

🤖 Generated with [Claude Code](https://claude.com/claude-code)
