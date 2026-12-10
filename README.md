# 🎲 Simple Quest Board v1.0.0-beta.7

Um quadro de missões simples e editável para o Mestre (GM) e visível para jogadores no Foundry VTT.

[![Versão](https://img.shields.io/badge/version-1.0.0--beta.7-blue)](https://github.com/paulocunhadev/simple-quest-board/releases/tag/v1.0.0-beta.7)
[![Foundry VTT](https://img.shields.io/badge/Foundry-VTT%2014.x+-green)](https://foundryvtt.com/)
[![Licença](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## ✨ Destaques desta Versão (beta.7)

| Item | Descrição |
|------|-----------|
| **Hotfix: cards clicáveis** | O overlay decorativo do hover cobria o card inteiro e interceptava todos os cliques/focuses (edição e exclusão impossibilitadas) — adicionado `pointer-events: none` nos pseudo-elementos decorativos |
| **Hotfix: janela não corta o layout** | A lista de missões agora ocupa exatamente a altura disponível (com rolagem interna) em vez de estourar a janela padrão de 620px e cortar o rodapé dos cards |

### Versões anteriores

| Versão | Destaques |
|--------|-----------|
| **beta.6** | Hotfix: template desbalanceado impedia a abertura do quadro (corrigido com a flag `showGMInputs`); macro "Abrir Quadro de Missões" criada no mundo como fallback quando o compêndio está travado |
| **beta.5** | Correções da revisão completa: Expand/Collapse reescrito (sem race condition), segurança (secrets não vazam em chat, sockets filtram emissor), busca com debounce, Drag & Drop robusto, código morto removido |
| **beta.4** | Alinhamento de release |
| **beta.3** | Patch de layout e acessibilidade: contraste WCAG (13.6:1), container queries, ARIA, ~118 linhas de CSS morto removidas |
| **beta.2** | UI/UX modernization (glassmorphism), Expand/Collapse Quests, notificações in-game, badge de recompensa pendente |

---

## 📦 Instalação no Foundry VTT

### Método 1: Manifest URL (Recomendado) ⭐

> **Nota:** as releases deste projeto são marcadas como *prerelease*, então a URL `/releases/latest/` não funciona. Use a URL versionada abaixo (ela é atualizada a cada release).

1. No Foundry VTT: `Configurações → Módulos`
2. Em **"Manifest URL"** insira:
   ```
   https://github.com/paulocunhadev/simple-quest-board/releases/download/v1.0.0-beta.7/module.json
   ```
3. Clique em **"Carregar"** (ou "Install Module")
4. Reinicie o Foundry quando solicitado

### Método 2: Carregar Arquivo ZIP

1. Baixe a release: https://github.com/paulocunhadev/simple-quest-board/releases/tag/v1.0.0-beta.7
2. Em "Assets", baixe `simple-quest-board.zip`
3. No Foundry: `Configurações → Módulos → Carregar Módulo...`
4. Selecione o ZIP e clique em "Abrir"
5. Reinicie o Foundry

---

## 🎨 Funcionalidades Principais

### Para GMs (Mestres):

- ✅ **Expand/Collapse Quests** - Botão `[+]` para ocultar detalhes das missões (estado persistente)
- ✅ **Templates de Missão Rápida** - 4 templates: Exploração, Combate, Social, Investigação
- ✅ **Drag & Drop** - Reordenar cards e soltar Atores/Itens do compêndio nas dropzones
- ✅ **Notificações Automáticas** - Players recebem atualizações no chat em tempo real
- ✅ **Compartilhar no Chat** - Card de missão formatado com valores salvos

### Para Players (Jogadores):

- ✅ **Interface Moderna** - Design RPG com tokens de contraste WCAG
- ✅ **Progress Bar Animada** - Visualize o avanço dos objetivos
- ✅ **Badge de Recompensa Pendente** - Indicador visual quando a missão é aceita
- ✅ **Aceitar Missão** - Um clique; o GM precisa estar online para validar

---

## 🔧 Requisitos

| Requisito | Versão |
|-----------|--------|
| Foundry VTT | v14.x+ (minimum e verified: 14) |
| Browser | Qualquer moderno |
| Sistema Operacional | Windows, macOS, Linux |

---

## 📚 Documentação

| Documento | Descrição |
|-----------|-----------|
| [CHANGELOG](docs/CHANGELOG.md) | Histórico completo de mudanças |
| [Archive](docs/archive/) | Release notes históricas (beta.1/beta.2 e Fase 1) |
| [CLAUDE.md](CLAUDE.md) | Arquitetura e guia de desenvolvimento |

---

## 🔍 Troubleshooting

### "Módulo não carrega"

1. Verifique a versão do Foundry (precisa ser v14.x ou superior)
2. Verifique o console do navegador (F12) por erros
3. Limpe cache: `Configurações → Geral → Limpar Cache de Imagens / Cache de CSS`
4. Confirme que a URL do manifest (versionada) existe para a tag atual

### "Erro ao conectar sockets"

- O socket só processa ações como GM; jogadores precisam de um GM ativo online
- Verifique se `socket: true` está no `module.json`
- Reinicie o Foundry após instalar/atualizar o módulo

---

## 🤝 Contribuição e Suporte

- **Issues:** https://github.com/paulocunhadev/simple-quest-board/issues
- **Releases:** https://github.com/paulocunhadev/simple-quest-board/releases
- **Código fonte:** https://github.com/paulocunhadev/simple-quest-board

---

## 📜 Licença

Este projeto é licenciado sob a MIT License.

---

## 👤 Créditos

**Criado e mantido por:** Paulo Brancalhão Cunha  
**Repository:** https://github.com/paulocunhadev/simple-quest-board

---

**Simple Quest Board v1.0.0-beta.7** - *"Simples, elegante e poderoso"* 🎲  
**Compatível com:** Foundry VTT v14.x+  
**Namespace:** `simple-quest-board`

---

*Última atualização: 10 de dezembro de 2026*