---
name: relatorio-melhorias-simple-quest-board
description: Relatório completo de funcionalidades existentes e sugestões de melhoria para o módulo Simple Quest Board
metadata:
  type: project
---

# 📊 Relatório de Análise do Módulo Simple Quest Board

## ✅ Funcionalidades Atuais Implementadas

### Core Features (Núcleo)

| Feature | Status | Descrição |
|---------|--------|-----------|
| **Sistema de Missões** | ✅ Implementado | Criação, edição e exclusão de missões via settings do Foundry |
| **Tipos de Quest** | ✅ Implementado | Main (Principal), Side (Sub Quest), Character (Personagem) |
| **Status de Missão** | ✅ Implementado | Available (Disponível), In Progress (Em Andamento), Completed (Concluída) |
| **Sincronização em Tempo Real** | ✅ Implementado | Via WebSockets para atualização entre GM e jogadores |

### Interface do Mestre (GM Tools)

| Feature | Status | Descrição |
|---------|--------|-----------|
| **Editor de Missão** | ✅ Implementado | Inputs inline para título, descrição, categoria, status |
| **Seleção de Imagem** | ✅ Implementado | File picker integrado para imagens de missão |
| **Gerenciamento de Contratantes** | ✅ Implementado | Dropzone para arrastar Ators + dialog para adicionar manualmente |
| **Checklist de Objetivos** | ✅ Implementado | Adicionar/remover/editar tarefas com checkbox de conclusão |
| **Sistema de Recompensas** | ✅ Implementado | Dropzone para Itens + tipos: Moedas, Item, Consumível |
| **Entrega Automática de Recompensas** | ⚠️ Parcial | Entrega de itens do Foundry ao ator que aceitou a missão |

### Interface do Jogador (Player Features)

| Feature | Status | Descrição |
|---------|--------|-----------|
| **Visualização de Missões** | ✅ Implementado | Cards legíveis mostrando todos os detalhes da missão |
| **Filtros Dinâmicos** | ✅ Implementado | Filtrar por status e categoria via dropdowns |
| **Busca por Texto** | ✅ Implementado | Pesquisa em tempo real no título e descrição |
| **Aceitar Missão** | ✅ Implementado | Botão para aceitar missões disponíveis |
| **Visualização de Objetivos** | ✅ Implementado | Lista de tarefas com indicação visual de conclusão |
| **Visualização de Recompensas** | ✅ Implementado | Tags coloridas mostrando recompensas recebíveis |
| **Visualização de Contratantes** | ✅ Implementado | Mostra quem ofereceu a missão |

### UX/UI Features

| Feature | Status | Descrição |
|---------|--------|-----------|
| **ApplicationV2** | ✅ Implementado | API moderna do Foundry V14 para alta performance |
| **Drag & Drop Reordenamento** | ✅ Implementado | Cards arrastáveis para reorganizar ordem das missões |
| **Dropzones Múltiplos** | ✅ Implementado | Áreas de drop distintas para contratantes e recompensas |
| **Chat Notifications** | ✅ Implementado | Notificações no chat quando missão é aceita ou concluída |
| **Macros no Compêndio** | ✅ Implementado | Macro automática "Abrir Quadro de Missões" no compêndio |

---

## 🎯 Funcionalidades Sugeridas para Implementação

### Alta Prioridade (Impacto Alto / Esforço Médio)

#### 1. **Notificações In-Game para Atualizações de Missão**
**Status:** ❌ Não implementado  
**Impacto:** 🔴 Alto  
**Complexidade:** 🟡 Média

```javascript
// Sugestão de implementação
Hooks.once("ready", () => {
  game.socket.on("module.simple-quest-board", (data) => {
    if (data.action === "notifyUpdate") {
      ui.notifications.info(`Missão "${data.quest.title}" foi atualizada por ${data.user.name}`);
    }
  });
});
```

**Benefícios:**
- Players sabem que uma missão mudou sem precisar abrir o quadro
- GMs podem alertar rapidamente sobre missões urgentes
- Melhora a experiência colaborativa

---

#### 2. **Drag & Drop para Dropzones (Arrastar Itors/Itens para Missões)**
**Status:** ⚠️ Parcialmente implementado  
**Impacto:** 🔴 Alto  
**Complexidade:** 🟡 Média

**Atual:** Só funciona com drop de Ator e Item via drag event.  
**Sugerido:** Permitir arrastar Itens diretamente do Compêndio para o dropzone de recompensas.

```javascript
// Adicionar listener para compendium drops
this.element.querySelectorAll(".reward-dropzone").forEach(dropzone => {
  dropzone.addEventListener("dragover", e => e.preventDefault());
  dropzone.addEventListener("drop", async (e) => {
    // Handle compendium item drops
  });
});
```

**Benefícios:**
- Fluxo de trabalho mais intuitivo para GMs
- Consistente com outras interfaces do Foundry
- Reduz cliques e diálogo popups

---

#### 3. **Sistema de Notas e Observações (GM Only)**
**Status:** ❌ Não implementado  
**Impacto:** 🟡 Médio  
**Complexidade:** 🟢 Baixa

**Sugestão:** Adicionar campo `notes` ao schema da missão para anotações privadas do GM.

```javascript
// Exemplo de estrutura
game.settings.register("simple-quest-board", "quests", {
  // ...
});

// Ao salvar, incluir notes se existir
if (input.value) quest.notes = input.value;
```

**Benefícios:**
- GM pode deixar pistas para si mesmo
- Anotações sobre NPCs relevantes
- Notas sobre localização do item no mundo

---

#### 4. **Indicador Visual de Missão Pendente na Interface Principal do Foundry**
**Status:** ❌ Não implementado  
**Impacto:** 🟡 Médio  
**Complexidade:** 🔴 Alto

**Sugestão:** Adicionar hook para mostrar missão aceita como "pendente" na ficha do personagem.

```javascript
// Hook para fichas de personagem
Hooks.once("ready", () => {
  game.settings.register("simple-quest-board", "activeQuest", {
    name: "Missão Atual do Personagem",
    scope: "world",
    config: false,
    type: String,
    default: ""
  });
});
```

**Benefícios:**
- Players lembram mais facilmente da missão atual
- Visual reminder na ficha do personagem
- Integração com sistemas de RPG existentes

---

### Média Prioridade (Impacto Médio / Esforço Médio)

#### 5. **Sistema de Difficulty/Rating para Missões**
**Status:** ❌ Não implementado  
**Impacto:** 🟡 Médio  
**Complexity:** 🟢 Baixa

**Schema Sugerido:**
```javascript
// Adicionar campo difficulty no schema
{
  id: "xxx",
  title: "Explorar a Caverna",
  difficulty: 1, // 1-5 scale
  danger: "low",
  experienceReward: 0 // XP ganho ao completar
}
```

**Benefícios:**
- Players podem avaliar se estão prontos para a missão
- GMs podem balancear dificuldade entre missões
- Facilita criação de arcs de quests progressivas

---

#### 6. **Multiplayer Sync para Aceitação de Missão (GM Approval)**
**Status:** ⚠️ Parcial implementado  
**Impacto:** 🟡 Médio  
**Complexity:** 🔴 Alto

**Atual:** Player aceita, GM recebe via socket e aprova manualmente.  
**Sugerido:** Player propõe aceitação → GM confirma com diálogo → Missão transferida para "in_progress".

```javascript
// Player propõe aceitação
game.socket.emit("module.simple-quest-board", {
  action: "requestQuestAcceptance",
  questId: id,
  playerName: game.user.character.name
});

// GM confirma/rejeita
Hooks.once("ready", () => {
  game.socket.on("module.simple-quest-board", (data) => {
    if (data.action === "approveQuest") {
      // Transferir missão para in_progress
    }
  });
});
```

**Benefícios:**
- Controle total do GM sobre quem aceita missões
- Previne spam de aceitação por players
- Notificações para players cujas missões foram transferidas

---

#### 7. **Histórico de Missões (Completas/Arquivadas)**
**Status:** ❌ Não implementado  
**Impacto:** 🟡 Médio  
**Complexity:** 🔴 Alto

**Sugestão:** Adicionar coleção `completedQuests` para manter histórico.

```javascript
game.settings.register("simple-quest-board", "completedQuests", {
  name: "Quest Board Data - Completed",
  scope: "world",
  config: false,
  type: Array,
  default: []
});
```

**Benefícios:**
- Players podem ver missões que já completaram
- GMs têm registro de progressão da campanha
- Recompensas acumuladas visíveis para todos

---

#### 8. **Filtros Avançados por Actor/Tag**
**Status:** ❌ Não implementado  
**Impacto:** 🟡 Médio  
**Complexity:** 🔴 Alto

**Sugestão:** Adicionar dropdowns para filtrar por:
- Ator específico (NPC contratante)
- Tag de missão (ex: "Combat", "Exploração", "Social")
- Recompensa mínima (ex: apenas missões com +100 PO)

**Benefícios:**
- Players podem encontrar missões alinhadas ao seu playstyle
- GMs podem segmentar missões por tipo de conteúdo
- Interface mais organizada para campanhas grandes

---

### Baixa Prioridade (Impacto Baixo / Esforço Baixo ou Médio)

#### 9. **Botão "Nova Missão Rápida" com Template**
**Status:** ❌ Não implementado  
**Impacto:** 🟡 Médio  
**Complexity:** 🟢 Baixa

**Sugestão:** Dialog rápido para criar missão baseada em template.

```javascript
// Exemplo de templates disponíveis
const QUICK_TEMPLATES = {
  exploration: {
    title: "Explorar X",
    description: "Descobrir a verdade sobre Y...",
    tasks: ["Chegar ao local X", "Encontrar Z", "Retornar"],
    rewards: ["100 PO", "Experiência"]
  },
  combat: {
    title: "Defender X de Y",
    description: "Proteger o templo das criaturas de Z...",
    tasks: ["Chegar ao local X", "Derrotar todas as criaturas", "Retornar"],
    rewards: ["50 PO", "Reputação +1"]
  }
};

// Adicionar selector no dialog de nova missão
```

**Benefícios:**
- GMs podem criar missões mais rápido
- Consistência entre missões da mesma campanha
- Reduz tempo de setup para sessions rápidas

---

#### 10. **Sistema de Flags para Missão (Quest Flags)**
**Status:** ❌ Não implementado  
**Impacto:** 🟢 Baixo  
**Complexity:** 🟡 Média

```javascript
// Exemplo de flags úteis
flags: {
  "simple-quest-board": {
    urgency: 0, // Prioridade da missão
    location: "", // Local onde a missão ocorre
    deadline: "", // Data limite (string)
    source: "NPC" // Quem deu a missão
  }
};
```

**Benefícios:**
- GMs podem marcar missões urgentes
- Filtrar por localização para organizar quests por região
- Facilita balanceamento de campanha

---

#### 11. **Indicador Visual de Recompensa Pendente**
**Status:** ❌ Não implementado  
**Impacto:** 🟢 Baixo  
**Complexity:** 🟡 Média

**Sugestão:** Quando missão é aceita, mostrar badge "Receber Recompensas" no card da missão.

```javascript
// Adicionar campo pendingRewards ao schema
game.settings.register("simple-quest-board", "quests", {
  // ...
});

// Ao renderizar player view, mostrar badge se status === "in_progress"
{{#if this.pendingRewards}}
<div class="rewards-badge">
  <i class="fas fa-gift"></i> Recompensas pendentes!
</div>
{{/if}}
```

**Benefícios:**
- Players lembram de verificar recompensas após completar missão
- Reduz reclamações sobre não receber itens
- Melhora UX geral da interface

---

#### 12. **Exportar/Importar Missões (JSON)**
**Status:** ❌ Não implementado  
**Impacto:** 🟡 Médio  
**Complexity:** 🔴 Alto

**Sugestão:** Botão para exportar todas as missões em arquivo JSON, com opção de importar.

```javascript
// Exportar
exportQuests() {
  const quests = game.settings.get("simple-quest-board", "quests");
  const dataStr = "data:text/json;charset=utf-8," + 
    encodeURIComponent(JSON.stringify(quests));
  
  const downloadAnchorNode = document.createElement('a');
  downloadAnchorNode.setAttribute("href", dataStr);
  downloadAnchorNode.setAttribute("download", "quest-board-export.json");
  downloadAnchorNode.click();
}

// Importar (requer handler de upload)
importQuests(file) {
  const reader = new FileReader();
  reader.onload = async (e) => {
    const quests = JSON.parse(e.target.result);
    const current = game.settings.get("simple-quest-board", "quests") || [];
    await game.settings.set("simple-quest-board", "quests", quests);
  };
  reader.readAsText(file);
}
```

**Benefícios:**
- Backup de missões da campanha
- Compartilhar quest arcs entre grupos
- Migrar entre campanhas/Foundry instances

---

### Funcionalidades Desejadas (Nice to Have)

#### 13. **Imagens em Background para Cards**
**Status:** ❌ Não implementado  
**Impacto:** 🟢 Baixo  
**Complexity:** 🟡 Média

**Sugestão:** Campo `backgroundImg` no schema que aparece atrás do card com overlay escuro.

```javascript
// Exemplo de renderização
<div class="quest-card" style="background: rgba(0,0,0,0.7);">
  <div class="quest-background-img" style="background-image: url('{{this.backgroundImg}}')">
    // Conteúdo do card...
  </div>
</div>
```

**Benefícios:**
- Atmosfera temática por região/campanha
- Visual mais imersivo
- Identificação rápida por contexto visual

---

#### 14. **Avatar de Actor que Aceitou Missão**
**Status:** ❌ Não implementado  
**Impacto:** 🟢 Baixo  
**Complexity:** 🔴 Alto

**Sugestão:** Mostrar miniatura do avatar do personagem que aceitou a missão (em vez de texto).

```javascript
// Ao aceitar, salvar UUID do actor
if (actor) quest.acceptedByUuid = actor.uuid;

// Ao renderizar, mostrar avatar
{{#if this.acceptedByUuid}}
<img src="{{await fromUuid(this.acceptedByUuid).then(a => a.img)}}" 
     class="quest-accepter-avatar" />
{{/if}}
```

**Benefícios:**
- Identificação visual rápida de quem está fazendo missão
- Menos texto, mais contexto visual
- Consistente com outras interfaces do Foundry

---

#### 15. **Recurso de Missão Pendente no Chat Sidebar**
**Status:** ❌ Não implementado  
**Impacto:** 🟡 Médio  
**Complexity:** 🔴 Alto

**Sugestão:** Adicionar dock widget que lista missões ativas do jogador com botão rápido para abrir missão correspondente.

```javascript
// Dock widget personalizado
ui.addSidebar("simple-quest-board-dock", {
  id: "simple-quest-board-dock",
  title: "Minhas Missões",
  position: 4,
  tab: "quests"
}, QuestBoardApp.DockWidgetClass);

class DockWidget extends SidebarDirectoryApplication {
  static defaultOptions = {...};
  
  _onRender() {
    // Renderizar lista de missões do jogador
  }
}
```

**Benefícios:**
- Access point rápido para missão ativa
- Visualização de múltiplas missões em um só lugar
- Similar ao dock de chat no Foundry

---

## 📈 Comparativa de Esforço x Benefício

### Matrix de Implementação (ROI)

| Feature | ROI | Sugerir |
|---------|-----|---------|
| Notificações In-Game | 🔴🔴🟢 Alto | ✅ Implementar primeiro |
| Drag & Drop para Compêndio | 🔴🔴🟢 Alto | ✅ Implementar primeiro |
| Indicador de Missão Pendente | 🔴🟠 Médio-Alto | ⚠️ Considerar depois |
| Sistema de Difficulty | 🔴🟡 Médio | ✅ Implementar em seguida |
| Histórico de Missões | 🔴🟡 Médio | ✅ Implementar em seguida |
| Notificação de Recompensa Pendente | 🔴🟢 Baixo | ✅ Implementar primeiro |
| Multiplayer Approval Flow | 🔴🟠 Médio-Alto | ⚠️ Considerar depois |
| Filtros Avançados | 🟠🟡 Médio-Baixo | ⚠️ Considerar depois |
| Templates de Missão Rápida | 🟢🟡 Médio-Baixo | ✅ Implementar primeiro |
| Flags para Missões | 🟢🟡 Médio-Baixo | ✅ Implementar em seguida |
| Indicador Visual do Actor que Aceitou | 🟢🟠 Médio-Alto | ⚠️ Considerar depois |
| Exportar/Importar JSON | 🟢🟡 Médio-Baixo | ✅ Implementar primeiro |
| Chat Sidebar Dock Widget | 🔴🔴🟢 Alto | ⚠️ Requer mais planejamento |
| Imagens em Background | 🟢🟡 Médio-Baixo | ✅ Implementar em seguida |

---

## 🛠️ Sugestões de Melhoria no Código Atual

### 1. **Tipagem TypeScript (Opcional, mas Recomendado)**
**Complexidade:** 🔴 Alto  
**Benefício:** 🔴 Alto

Migrar do JavaScript puro para TypeScript para:
- Melhor IDE support (Intellisense)
- Refatoração mais segura
- Documentação inline automática
- Catch errors de runtime mais cedo no dev cycle

**Sugestão Inicial:** Converter apenas o `QuestBoardApp` class.

---

### 2. **Separação de Lógica: Model / View / Controller (MVVM)**
**Complexidade:** 🔴 Alto  
**Benefício:** 🟡 Médio

Atual código está acoplado no mesmo arquivo `.js`.

**Sugestão:** Separar em:
- `quest-board.model.js` - Schema, types, validations
- `quest-board.view.js` - Renderização do template
- `quest-board.controller.js` - Handlers de eventos
- `quest-board.socket.js` - WebSocket handlers

---

### 3. **Validação de Dados nos Inputs**
**Complexidade:** 🟢 Baixa  
**Benefício:** 🟢 Médio

Adicionar validação antes de salvar missões:

```javascript
// Ao salvar missão
const quest = { ... };

// Validação básica
if (!quest.title.trim()) {
  ui.notifications.error("Título é obrigatório!");
  return;
}

// Limpar inputs
quest.title = quest.title.trim();
quest.description = quest.description?.trim() || "";
```

---

### 4. **Lazy Loading do Template**
**Complexidade:** 🟡 Média  
**Benefício:** 🟢 Médio

Atual: Template é renderizado em cada update, incluindo chat messages.

**Sugestão:** Caching de enriched HTML para evitar processar repetidamente a mesma missão.

```javascript
// Cache de templates processados
const templateCache = new Map();

async function getCachedEnrichedHTML(description) {
  const key = description || "";
  
  if (templateCache.has(key)) {
    return templateCache.get(key);
  }
  
  const enriched = await TextEditor.enrichHTML(description, { async: true });
  templateCache.set(key, enriched);
  
  return enriched;
}

// Limpar cache quando GM atualiza missões
if (game.user.isGM) {
  templateCache.clear();
}
```

---

### 5. **Error Handling Melhorado**
**Complexidade:** 🟡 Média  
**Benefício:** 🟢 Médio

Atual: Erros são capturados implicitamente sem logging.

**Sugestão:** Adicionar console logging para debugging:

```javascript
try {
  await game.settings.set("simple-quest-board", "quests", updated);
} catch (err) {
  console.error("Erro ao salvar missão:", err);
  ui.notifications.error("Não foi possível salvar a missão. Verifique os logs.");
}
```

---

### 6. **Remoção de Código Morto / Legacy**
**Complexidade:** 🟢 Baixa  
**Benefício:** 🟢 Médio

Atual código tem referências a `AudioHelper` (linha 456) que não está definida.

**Ação:** Remover ou implementar `AudioHelper`:

```javascript
// Opção 1: Remover linha
// AudioHelper.play({ src: "sounds/lock.wav", volume: 0.8 }, true);

// Opção 2: Implementar com soundManager do Foundry
import { playSound } from "@modules/soundmanager";

playSound("soundEffects/correct.wav", 1, "quest-board");
```

---

## 📋 Roadmap Sugerido por Fase

### Fase 1: Melhorias de UX (Semanas 1-2)
- [ ] Add Notificações In-Game para atualizações
- [ ] Implementar Drag & Drop para Compêndio
- [ ] Adicionar notificação visual de recompensa pendente
- [ ] Templates de missão rápida

### Fase 2: Funcionalidades Essenciais (Semanas 3-5)
- [ ] Sistema de Difficulty/Rating
- [ ] Histórico de missões completadas
- [ ] Exportar/Importar JSON
- [ ] Validation de inputs

### Fase 3: Multiplayer & Collaboration (Semanas 6-8)
- [ ] Multiplayer approval flow para aceitar missões
- [ ] Notificações in-game melhoradas
- [ ] Indicar quem aceitou a missão com avatar

### Fase 4: Avançado & Polish (Semanas 9-12+)
- [ ] Chat Sidebar Dock Widget
- [ ] Imagens em background
- [ ] Flags de missão avançadas
- [ ] Migrar para TypeScript (opcional)

---

## 🎨 Melhorias Visuais Sugeridas

### 1. **Dark Mode Opcional**
Adicionar toggle para alternar tema claro/escuro:

```css
[data-theme="dark"] .quest-card {
  background: rgba(40, 40, 40, 0.9);
  border-color: #3a3a3a;
}
```

### 2. **Animations Suaves para Status Changes**
Transições CSS quando missão muda de status:

```css
.quest-card {
  transition: all 0.3s ease;
}

.quest-card.status-completed {
  opacity: 0.7;
  transform: scale(0.98);
}

.quest-card.dragging {
  opacity: 0.5;
  transform: scale(1.02);
}
```

### 3. **Badges de Difficulty Coloridas**
```css
.difficulty-1, .difficulty-easy { border-left-color: #22c55e; }
.difficulty-2, .difficulty-medium { border-left-color: #eab308; }
.difficulty-3, .difficulty-hard { border-left-color: #ef4444; }
.difficulty-4, .difficulty-dangerous { border-left-color: #a855f7; }
.difficulty-5, .difficulty-lethal { border-left-color: #dc2626; }
```

---

## 🔧 Melhorias Técnicas Sugeridas

### 1. **CORS para File Picker**
Atual implementation pode falhar com imagens externas. Adicionar fallback:

```javascript
new FilePicker({
  type: "image",
  current: quest?.img || "",
  allowExternal: true, // Permitir imagens externas
  callback: async (path) => { ... }
});
```

### 2. **Debouncing para Salvamentos**
Salvar apenas quando usuário parar de digitar:

```javascript
let saveTimeout;
input.addEventListener("blur", async () => {
  clearTimeout(saveTimeout);
  saveTimeout = setTimeout(async () => {
    await this.saveStateFromDOM();
  }, 500); // Salvar após 500ms
});
```

### 3. **Web Workers para Processamento de Templates**
Mover processamento pesado para worker:

```javascript
// No index.html ou similar
<script>
const questWorker = new Worker("quest-worker.js");
questWorker.postMessage({ action: "enrich", text: description });
</script>
```

---

## 📝 Checklist de Manutenção Sugerido

### Semanal
- [ ] Verificar logs do Foundry para erros
- [ ] Testar em diferentes browsers/versions
- [ ] Validar compatibilidade com atualização de sistema D&D 3.5e

### Mensal
- [ ] Review de código para refatoração
- [ ] Adicionar testes unitários (opcional)
- [ ] Atualizar CHANGELOG.md com mudanças

### A cada Release
- [ ] Verificar notas de atualização no README
- [ ] Criar release tag no GitHub
- [ ] Publish new version via manifest URL

---

## 📊 Conclusão

### Resumo das Melhoria Prioritárias:

| # | Feature | Dificuldade | Tempo Estimado | ROI |
|---|---------|-------------|----------------|-----|
| 1 | Notificações In-Game | 🟢 Média | 2h | 🔴🔴 Alto |
| 2 | Drag & Drop Compêndio | 🟡 Baixa-Média | 3h | 🔴🔴 Alto |
| 3 | Recompensa Pendente Badge | 🟢 Baixa | 1h | 🔴🟠 Médio-Alto |
| 4 | Mission Templates | 🟢 Baixa | 2h | 🔴🟡 Médio |
| 5 | Sistema Difficulty | 🟡 Média | 4h | 🔴🟡 Médio |
| 6 | Exportar/Importar | 🟡 Média | 3h | 🔴🟢 Baixo-Médio |
| 7 | Histórico Missões | 🔴 Alta | 6h | 🔴🟡 Médio |
| 8 | Multiplayer Approval | 🔴 Alta | 8h+ | 🔴🟠 Médio-Alto |

### Estimativa Total para Todas as Features: **~30-40 horas de desenvolvimento**

### Recomendação: Começar pela Fase 1 (UX/Quick Wins) e iterar baseado no feedback dos usuários.

---

*Documento gerado automaticamente por análise do código-fonte do módulo Simple Quest Board.*

🤖 Generated with [Claude Code](https://claude.com/claude-code)