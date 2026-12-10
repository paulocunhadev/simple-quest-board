# CHANGELOG - Simple Quest Board

All notable changes to this project will be documented in this file.

## [1.0.0-beta.8] - 2026-12-10

Hotfix beta.8 — a correção de rolagem do beta.7 não resolveu o problema: a cadeia de altura do ApplicationV2 quebrava no wrapper das PARTS.

### 🐛 Correções
- **Scroll/altura ainda quebrado (causa raiz):** o Foundry renderiza as PARTS dentro de um wrapper `[data-application-part]` que **não é flex por padrão** — o `height: 100%` do container (beta.7) resolvia para `auto` porque o wrapper não tinha altura definida, e a lista nunca rolava. Corrigido com a cadeia flex completa: `.window-content` → `[data-application-part]` → `.quest-board-container` → `.quest-list`, todos com `flex: 1; min-height: 0` (padrão de áreas roláveis do ApplicationV2, cf. TOR2E ADR-0010)
- **Preservação de scroll:** adicionada a propriedade `scrollable: [".quest-list"]` na PARTS `main` — o Foundry preserva a posição de rolagem entre re-renders (antes, cada re-render resetava o scroll para zero)
- **Removido o `!important`** do overflow em `.window-content` — a cadeia flex agora resolve a altura corretamente; o `overflow-y: auto` permanece como rede de segurança sem `!important`

---

## [1.0.0-beta.7] - 2026-12-10

Hotfix beta.7 — correções de interação e layout relatadas nos testes reais do beta.6:

### 🐛 Correções
- **Cards não clicáveis (interação bloqueada):** o pseudo-elemento decorativo `.quest-card:hover::after` (glow de hover com `inset: -4px`) cobria o card inteiro **sem** `pointer-events: none`. Máscaras CSS (`mask-composite`) afetam apenas a pintura, não o hit-testing — então o overlay interceptava todos os cliques e foces: inputs não recebiam clique/foco e os botões de ação (excluir, compartilhar etc.) nunca disparavam (o target do evento virava o próprio `.quest-card`, sem `data-action`, e a delegação do ApplicationV2 não encontrava nada). Adicionado `pointer-events: none` em todos os pseudo-elementos decorativos: `quest-card::before`, `quest-card:hover::after`, `progress-bar-fill::after` e `quest-rewards-badge::before`
- **Janela cortando o layout das missões:** `.quest-list` tinha `max-height: 520px` fixa — header (~44px) + gaps + paddings somavam ~604px contra ~588px úteis na janela padrão de 620px, cortando o rodapé dos cards. Agora `.quest-board-container` usa `height: 100%` e `.quest-list` usa `flex: 1 1 auto; min-height: 0` (ocupa exatamente o espaço restante da janela, rolando internamente); como rede de segurança, `#simple-quest-board .window-content` recebeu `overflow-y: auto` (o Foundry v13+ não garante rolagem do wrapper da janela — issues #11186/#13699 do core)

---

## [1.0.0-beta.6] - 2026-12-10

Hotfix beta.6 — erros relatados em testes reais com Foundry VTT v14 (não capturados pela revisão estática do beta.5):

### 🐛 Correções
- **Template do quadro quebrado (app não abria):** o bloco `{{#if ../isGM}}` (chrome do GM: botão de colapsar + drag handle) nunca era fechado e um `{{#unless}}` aninhado dentro de `{{#if}}` estava malformado — o Handlebars falhava com *"unless doesn't match if"* (e, estruturalmente, o `{{else}}` do vazio pertencia ao bloco errado). Restruturado com a flag de contexto `showGMInputs` (GM && expandido) e `{{/if}}` fechando corretamente após o drag handle
- **Macro em compêndio travado:** o hook `ready` estourava *"You may not create documents in the locked compendium"* (rejeição não tratada). Agora detecta `pack.locked` e cria a macro **no mundo** como fallback (uma única vez, identificada pela flag `autoCreated`); todo o bloco foi protegido com `try/catch`
- **`LOCK` do compêndio removido do repositório:** artefato de runtime de 0 bytes commitado desde o início (o compêndio era vazio — nenhum `.ldb` — e a macro nunca existiu nele); entrada `packs/**/LOCK` adicionada ao `.gitignore`

---

## [1.0.0-beta.5] - 2026-12-10

Release de correções: aplica todos os itens da revisão completa do projeto (auditoria beta.4).

### 🐛 Correções Críticas
- **Expand/Collapse reescrito:** a classe `is-collapsed` agora é renderizada pelo template a partir de `isCollapsed` no contexto (elimina race condition entre manipulação manual de classes e re-render assíncrono do `updateSetting` hook)
- **Lógica invertida corrigida:** a classe `quest-header-inputs` só era aplicada quando o card estava *colapsado* (branch `{{else}}` incorreta) — corrigida para aplicar apenas quando expandido
- **IDs normalizados como string** em todas as comparações de colapso (`String(q.id)` / `.map(String)`) — corrige falha de igualdade estrita quando IDs são números
- **Deduplicação** do array `collapsedQuests` via `Set` (IDs não podem mais se duplicar)
- **Hook `updateSetting`** agora também re-renderiza o quadro quando `collapsedQuests` muda

### 🔒 Segurança
- **Vazamento de segredos corrigido:** `_onGMNotify()` usava `secrets: game.user.isGM` ao enriquecer a descrição enviada para o chat de *todos* os players — agora sempre `secrets: false`
- **Sockets:** emissões incluem `userId: game.user.id` e o handler GM ignora mensagens originadas pelo próprio cliente (evita duplicação e spoofing entre GMs)

### ⚡ Melhorias
- **Busca com debounce (200 ms)** + restauração de foco e cursor após re-render (antes: re-render a cada tecla perdia o foco do campo)
- **Drag & Drop:** listener `dragend` limpa o estado de arraste; `dragover` só aceita drop com card do quadro em movimento; cards colapsados cancelam o drag com `preventDefault()`
- **#onShareQuest** salva edições pendentes no DOM antes de compartilhar (evita compartilhar estado stale)
- **#onAddQuest** migrado de `Dialog.prompt` (legado) para `DialogV2.prompt`

### 🧹 Limpeza
- **Código morto removido:** ação `distributeRewards` (sem botão no template) e handler `#onDistributeRewards`; ~40 linhas de CSS `.drag-over` (nunca ativado por JS)
- **Chat cards:** selectores CSS corrigidos (`.simple-quest-board.chat-card` / `.simple-quest-notification.chat-card` — o seletor antigo nunca casava com nenhum template) e classe `quest-card` removida das raízes dos templates de chat (estilos do quadro não vazam mais para o chat)
- **Acessibilidade:** typo "Recolher missao" → "Recolher missão"; `aria-expanded`/`aria-label` sempre corretos (renderização dirigida por template)
- **Guards de GM** verificados em todos os handlers de remoção (contratantes/objetivos/recompensas)

### 📦 Release Engineering
- `module.json`: manifest e download agora apontam para URLs **versionadas** (`/releases/download/v1.0.0-beta.5/...`) — corrige o 404 do `/releases/latest/` (todas as releases são prerelease)
- Documentação sincronizada: README, CLAUDE.md e CHANGELOG atualizados; arquivos obsoletos de release (beta.1/beta.2) movidos para `docs/archive/`; `.vs/` removido do controle de versão e `.gitignore` corrigido

---

## [1.0.0-beta.4] - 2026-12-08

### 🔧 Release
- Alinhamento de versão no `module.json` para publicação da release beta.4
- Documentação de release corrigida (arquivos de status antigos)

---

## [1.0.0-beta.3] - 2026-12-08

### 🎨 Patch de Layout e Acessibilidade
- **Contraste WCAG:** tokens de texto invertidos para legibilidade sobre superfícies escuras (razões ~13.6:1 e ~6.7:1)
- **Status ativos:** `status-available` reativado (seletores mortos `status-active` corrigidos); concluído desaturado com título riscado
- **Container queries:** layouts agora respondem à largura da janela do Foundry (não ao viewport); header com `flex-wrap`
- **ARIA:** `aria-expanded`/`aria-label` no botão de colapsar, `aria-label` na busca; classe `display-none` invertida removida
- **CSS morto:** ~118 linhas removidas (overlay do image-picker, distribute-rewards, data-new, scrollbars inválidas); seletor `.quest-assignee` restaurado; keyframe órfão corrigido

---

## [1.0.0-beta.2] - 2026-11-30

### 🎨 UI/UX Modernization
- **Complete CSS redesign** com glassmorphism e efeitos visuais modernos
- **Smooth transitions** em todos os elementos interativos
- **Enhanced hover effects** com escala, sombras e gradientes animados
- **Animated progress bar** com efeito de brilho pulsante
- **Responsive scrollbar styling** personalizado
- **Staggered entrance animations** para cards ao carregar

### 📦 Expand/Collapse Quests
- **[+] Botão toggle** na parte superior esquerda das missões (GM only)
- **Ocultação suave** de detalhes quando não estão sendo editados
- **Estado persistente** salvo em `game.settings`
- **Visual feedback claro** com ícone rotacionado 45° ao colapsar
- **Compatível com Drag & Drop** - reordenação respeita estado colapsado
- **Redução de poluição visual** - cards colapsados ocupam apenas ~40% do espaço

### 📝 Features (Fase 1 - Quick Wins)
- **Notificações In-Game:** template `quest-notification.hbs` + método `_onGMNotify()` para notificações automáticas no chat
- **Badge de Recompensa Pendente:** badge dourado brilhante com animação pulse-gold na visualização do jogador
- **Templates de Missão Rápida:** 4 templates pré-configurados (Exploração, Combate, Social, Investigação)

### 🔧 Technical Improvements
- Variáveis CSS (`:root`) para tema consistente
- Sistema de cores semântico (status, categoria, UI)
- Suporte a dark mode nativo (design dark-first)
- Melhorias de acessibilidade (focus-visible states)

---

## [1.0.0-beta.1] - 2026-09-01

### ✨ Notificações In-Game
- Implementação do sistema de notificações para atualizações GM→Players
- Chat messages automáticos ao aceitar/completar missões

### 🏆 Badge de Recompensa Pendente
- Indicador visual quando player precisa verificar recompensas

### 📝 Templates de Missão Rápida
- Sistema de templates para criação acelerada de missões

---

## [1.0.0-beta] - Início do desenvolvimento

### 🎯 Objetivo Principal
Módulo de quadro de missões para Foundry VTT v14+ com:
- Sincronização GM-Player via WebSockets
- Sistema de recompensas e tasks
- Compartilhamento de missões no chat
- Drag & drop de itens do compêndio

### 🎨 Design System Inicial
- Tema dark profissional (inspirado em RPG)
- Cores semânticas para status e categorias
- Layout responsivo com Foundry VTT API

---

## 🚀 Roadmap Futuro

### Fase 2 (Em Desenvolvimento)
- [ ] Sistema de dificuldade/rating para missões
- [ ] Histórico de missões completadas
- [ ] Exportar/Importar missões em JSON
- [ ] Validação de inputs (max chars, required fields)

### Fase 3 (Planejamento)
- [ ] Coleção de missões favoritas
- [ ] Sistema de reputação por categoria
- [ ] Integração com sistemas D&D 3.5e nativos
- [ ] Importar missões de outros módulos