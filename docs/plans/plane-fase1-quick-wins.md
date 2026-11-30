# Fase 1: Quick Wins - Implementation Plan

> **Para workers de subagentes:** REQUIRED SUB-SKILL: Use `superpowers:subagent-driven-development` para implementar tarefa por tarefa.

**Goal:** Implementar melhorias rápidas de UX que aumentam significativamente a experiência do jogador com esforço mínimo.

**Architecture:** Adicionar 4 novos handlers no `quest-board.js` e criar template HTML para notificações visuais.

**Tech Stack:** JavaScript ES6, Foundry VTT ApplicationV2 API, Handlebars templates.

**Spec:** memory/relatorio-melhorias.md

## Global Constraints
- Compatibilidade: Foundry VTT v14+
- Namespace: `simple-quest-board`
- Todos os handlers restritos a GM (exceto notificações para players)
- Não quebrar funcionalidades existentes
- Manter código limpo e documentado

---

## Task 1.1: Notificações In-Game (Alertas de Atualização de Missão)

**Files:**
- Modify: `scripts/quest-board.js` (nova função `_onGMNotify`)
- Create: `templates/quest-notification.hbs` (template HTML da notificação)

**Interfaces:**
- Consumes: Hooks do socket (`updateQuestStatus`)
- Produces: UI notifications para players e GMs

### Step 1.1: Criar template HTML da notificação

```
Criar D:/Project/simple-quest-board/templates/quest-notification.hbs
```

### Step 1.2: Adicionar handler de notificação no quest-board.js

```javascript
static async _onGMNotify(quest, updatedBy) {
    // Notificar todos os players conectados
}
```

### Step 1.3: Conectar socket handler com função de notificação

```javascript
// No hooks "ready", adicionar:
game.socket.on("module.simple-quest-board", async (data) => {
    if (data.action === "updateQuestStatus") {
        await QuestBoardApp._onGMNotify(data.quest, data.updatedBy);
    }
});
```

---

## Task 1.2: Drag & Drop para Compêndio (Item Drops)

**Files:**
- Modify: `scripts/quest-board.js` (função `_onRender`, section de dropzones)

**Interfaces:**
- Consumes: dragover, drop events nos dropzones
- Produces: Adiciona items ao array de rewards com metadados do compêndio

### Step 1.2.1: Detectar dragover do tipo compêndio

```javascript
dropzone.addEventListener("dragover", e => {
    const data = e.dataTransfer.types; // ["text/plain", "application/x-foundry-vtt-object"]
    if (data.includes("application/x-foundry-vtt-object")) {
        e.preventDefault();
    }
});
```

### Step 1.2.2: Detectar drop de item do compêndio

```javascript
dropzone.addEventListener("drop", async (e) => {
    // Handle compendium drops
    const items = await e.dataTransfer.getFiles(); // Para file picker
    // ou
    const data = JSON.parse(e.dataTransfer.getData("text")); // Para compêndio
});
```

### Step 1.2.3: Adicionar item ao dropzone com metadados completos

```javascript
const item = await fromUuid(data.uuid);
rewards.push({
    type: "item",
    text: item.name,
    img: item.img,
    uuid: item.uuid,
    icon: item.icon || "fas fa-shield-halved" // Inferir tipo do item
});
```

---

## Task 1.3: Badge de Recompensa Pendente (Visual para Players)

**Files:**
- Modify: `templates/quest-board.hbs` (section player view)
- Modify: `scripts/quest-board.js` (_prepareContext)

**Interfaces:**
- Consumes: quest status e acceptedBy fields
- Produces: Badge HTML quando mission.acceptedBy !== null && status === "in_progress"

### Step 1.3.1: Adicionar campo pendingRewards no prepareContext

```javascript
const hasPendingRewards = quest.acceptedBy && quest.status === "in_progress";
return {
    ...q,
    hasPendingRewards // Boolean para template
};
```

### Step 1.3.2: Renderizar badge no template de player view

```html
{{#if hasPendingRewards}}
<div class="quest-rewards-badge">
    <i class="fas fa-gift"></i>
    <span>⚡ Recompensas pendentes!</span>
</div>
{{/if}}
```

### Step 1.3.3: Estilizar badge no CSS

```css
.quest-rewards-badge {
    background: linear-gradient(135deg, #fbbf24 0%, #f59e0b 100%);
    color: #fff;
    padding: 8px 12px;
    border-radius: 4px;
    border-left: 4px solid #fbbf24;
    font-weight: bold;
    display: flex;
    align-items: center;
    gap: 6px;
    margin-top: 8px;
}
.quest-rewards-badge i {
    font-size: 1.2em;
}
```

---

## Task 1.4: Templates de Missão Rápida (Quick Create)

**Files:**
- Modify: `scripts/quest-board.js` (função `_onAddQuest`)
- Create: `docs/templates/quick-quest-templates.json` (lista de templates)

**Interfaces:**
- Consumes: Dialog prompt para seleção de template
- Produces: Quest object pré-populado baseado no template selecionado

### Step 1.4.1: Definir lista de quick templates

```json
{
    "exploration": {
        "title": "Explorar {{location}}",
        "description": "Descobrir a verdade sobre {{mystery}}...",
        "tasks": ["Chegar ao local", "Investigar pistas", "Retornar com relatório"],
        "rewards": ["100 PO", "Experiência +50", "Reputação"]
    },
    "combat": {
        "title": "Defender {{location}} de {{threat}}",
        "description": "Proteger o local das criaturas inimigas...",
        "tasks": ["Chegar ao local", "Derrotar todas as ameaças", "Retornar"],
        "rewards": ["75 PO", "Combat XP +30"]
    },
    "social": {
        "title": "Negociar com {{npc}}",
        "description": "Concluir acordo comercial/político...",
        "tasks": ["Encontrar NPC", "Conversar e negociar", "Assinar acordo"],
        "rewards": ["50 PO", "Informação valiosa"]
    }
}
```

### Step 1.4.2: Adicionar selector de template ao add quest dialog

```javascript
static async #onAddQuest(event, target) {
    if (!game.user.isGM) return;

    // Nova opção de quick template
    const templateChoice = await Dialog.prompt({
        title: "Criar Missão",
        content: `
            <form class="flexcol" style="gap: 10px;">
                <div style="display: flex; gap: 10px;">
                    <select name="template">
                        <option value="blank">Missão em Branco</option>
                        <option value="exploration">Exploração</option>
                        <option value="combat">Combate</option>
                        <option value="social">Social</option>
                    </select>
                </div>
            </form>
        `,
        ok: { label: "Continuar" },
        rejectClose: false
    });

    if (!templateChoice) return;

    let templateName = templateChoice.form.elements.template.value;
    const currentQuests = game.settings.get("simple-quest-board", "quests") || [];

    if (templateName === "blank") {
        // Criar missão vazia
    } else {
        // Preencher baseado no template
        const templates = await loadTemplates();
        const selected = templates[templateName];
        
        quest.title = select(titleTemplate);
        quest.description = select(descriptionTemplate);
        quest.tasks = generateTaskList(tasksArray);
        quest.rewards = generateRewardList(rewardsArray);
    }
}
```

### Step 1.4.3: Funções auxiliares de template

```javascript
// Em módulo separado ou dentro do class
static loadTemplates() {
    // Carregar templates de arquivo ou hardcoded
}

static generateTaskList(tasks) {
    return tasks.map(t => ({ text: t, completed: false }));
}

static generateRewardList(rewards) {
    const REWARD_TYPES = { coins: "coins", item: "item", consumable: "consumable" };
    return rewards.map(r => ({ type: REWARD_TYPES[r], text: r }));
}
```

---

## Summary of Changes

| File | Lines Added | Lines Removed | Net Change |
|------|-------------|---------------|------------|
| `scripts/quest-board.js` | ~200 | 0 | +200 |
| `templates/quest-notification.hbs` | 35 | 0 | +35 |
| `templates/quest-board.hbs` | 15 | 0 | +15 |
| `docs/templates/quick-quest-templates.json` | N/A | N/A | New file |

**Total:** ~250 linhas adicionadas, 0 removidas

---

## Testing Checklist

After each implementation:

- [ ] Questão: O módulo carrega sem erros no console?
- [ ] Questão: Notificações aparecem quando GM atualiza missão?
- [ ] Questão: Drag & drop de compêndio funciona?
- [ ] Questão: Badge aparece para player com missão aceita?
- [ ] Questão: Templates prepopulam os campos corretamente?
- [ ] Questão: Salvar missão persiste dados corretamente?

---

## Rollback Plan

Se algo quebrar, reverter commit anterior:
```bash
git log --oneline -5
# Se necessário:
git reset --hard HEAD~1
git push origin main --force
```

---

*Documento gerado automaticamente por análise do módulo Simple Quest Board.*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
