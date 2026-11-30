# 🚀 Guia de Instalação - Simple Quest Board v1.0.0-beta.2

## ✨ Destaques desta Versão

| Feature | Descrição |
|---------|-----------|
| **Expand/Collapse Quests** | Botão toggle para ocultar detalhes das missões (GM only) |
| **Glassmorphism UI** | Efeitos de vidro com backdrop-filter blur modernos |
| **Animated Progress Bar** | Barra de progresso com shine effect pulsante |
| **Enhanced Hover Effects** | Glow halo animado em todos os cards |
| **Notificações In-Game** | Sistema WebSocket GM→Players completo |
| **Badge Recompensa Pendente** | Indicador visual brilhante quando missão aceita |

---

## 📦 Métodos de Instalação

### Método 1: Instalação Direta via Manifest URL ⭐ (Recomendado)

Esta é a forma mais fácil! O Foundry vai baixar automaticamente tudo o que precisa.

#### Passo a Passo:

1. **No Foundry VTT:**
   ```
   Configurações → Módulos
   ```

2. **Em "Manifest URL" insira:**
   ```
   https://github.com/paulocunhadev/simple-quest-board/releases/latest/download/module.json
   ```

3. **Clique em "Carregar"**

4. **Aguarde o download automático** (o Foundry vai baixar automaticamente)

5. **Reinicie o Foundry** quando solicitado

---

### Método 2: Carregar Arquivo ZIP Manualmente

1. **Baixe a release do GitHub:**
   - Acesse: https://github.com/paulocunhadev/releases/tag/v1.0.0-beta.2
   - Clique em "Assets"
   - Baixe `simple-quest-board.zip`

2. **No Foundry VTT:**
   ```
   Configurações → Módulos → Carregar Módulo...
   ```

3. **Selecione o arquivo ZIP** e clique em "Abrir"

4. **Reinicie o Foundry** quando solicitado

---

### Método 3: URL Direta de Download

O Foundry também pode baixar diretamente usando este link:

```
https://github.com/paulocunhadev/releases/download/v1.0.0-beta.2/simple-quest-board.zip
```

**Como usar:**
1. Vá em `Configurações → Módulos`
2. Clique em **"Carregar módulo a partir de URL"**
3. Cole o link acima
4. Clique em **"Carregar"**
5. Reinicie o Foundry quando solicitado

---

## ✅ Verificação de Instalação

Após instalar, verifique se tudo está funcionando:

1. **Crie um teste:** Abra uma nova missão no Quadro de Missões
2. **Teste Drag & Drop:** Arraste um ator do compêndio para adicionar como contratante
3. **Teste Notificações:** Como GM, altere status de uma missão e verifique se o player recebe notificação

---

## 🔧 Configuração Opcional

### Teclas de Atalho (Configurar em Macros)

Você pode criar macros personalizadas no Foundry:

```json
{
  "name": "Abrir Quadro de Missões",
  "type": "macro",
  "content": "/w \"%2\" { $Scene = game.scenes.active.name; } openQuestBoard({$id: 'quest-board', $viewMode: 'GM'})"
}
```

### Configurar Tecla F8 (Opcional)

1. **Configurações → Atalhos de Teclado**
2. **Adicione:**
   - Ação: `Abrir Quadro de Missões`
   - Teclas: `F8`

---

## 📋 Requisitos

| Requisito | Versão Mínima |
|-----------|---------------|
| Foundry VTT | v14.x+ |
| Browser | Qualquer moderno com WebGL |
| Sistema Operacional | Windows, macOS, Linux |

---

## 💾 Dados Persistentes

Após a instalação inicial, o módulo salvará automaticamente:

- ✅ **Configurações em `game.settings`**
- ✅ **Compêndio de macros `quest-board-macros`**
- ✅ **Estado de quests colapsadas (se usar feature Expand/Collapse)**

---

## 🔍 Troubleshooting

### "Módulo não carrega"

1. **Verifique a versão do Foundry:** Precisa ser v14.x ou superior
2. **Verifique o console:** Clique com botão direito → Ver Console
3. **Limpe cache:** Vá em Configurações → Geral → Limpar Cache de Imagens/Cache de CSS

### "Erro ao conectar sockets"

O socket só funciona como GM:
- Como GM, verifique se `socket: true` está no `module.json`
- Reinicie o Foundry após instalar/atualizar o módulo

### "Cards não aparecem"

1. **Verifique os filtros:** Clique nos dropdowns de filtro superior
2. **Limpe cache de scripts:** Configurações → Geral → Limpar Cache de CSS/JavaScript

---

## 📚 Documentação Completa

| Documento | Descrição |
|-----------|-----------|
| [CHANGELOG](./CHANGELOG.md) | Histórico completo de mudanças |
| [EXPAND_COLLAPSE_FEATURE](./docs/EXPAND_COLLAPSE_FEATURE.md) | Guia da nova feature |
| [RELEASE_NOTES](./RELEASE_NOTES_v1.0.0-beta.2.md) | Release notes detalhadas |
| [RELEASE_GUIDE](./.github/RELEASE_GUIDE.md) | Guia de publicação manual |

---

## 🌐 Links Úteis

- **GitHub Repo:** https://github.com/paulocunhadev/simple-quest-board
- **Releases Page:** https://github.com/paulocunhadev/releases
- **Issue Tracker:** https://github.com/paulocunhadev/simple-quest-board/issues

---

## 🤝 Suporte e Contribuição

Relate problemas ou faça contribuições no GitHub:
https://github.com/paulocunhadev/simple-quest-board/issues

---

**Simple Quest Board v1.0.0-beta.2** - *Simples, elegante e poderoso* 🎲  
*Generated with [Claude Code](https://claude.com/claude-code)*
