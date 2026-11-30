# 🚀 Guia de Publicação do Release v1.0.0-beta.2

## Instruções para Criar o GitHub Release

### Método 1: Via Website GitHub (Recomendado)

1. **Vá para:** https://github.com/paulocunhadev/simple-quest-board/releases/new

2. **Tags** campo:
   ```
   v1.0.0-beta.2
   ```

3. **Title** do Release:
   ```
   v1.0.0-beta.2 - Expand/Collapse Quests + UI/UX Modernization
   ```

4. **Generate release notes** ← Marque esta opção!

5. **Click em "Publish release"**

6. **Baixe o arquivo ZIP:** Vá para Downloads → Clique no link `simple-quest-board.zip`

---

### Método 2: Via API (Automático)

```bash
# Substitua TOKEN pelo seu GitHub Personal Access Token com scope repo
curl -X POST https://api.github.com/repos/paulocunhadev/simple-quest-board/releases \
  -H "Authorization: token SEU_TOKEN_AQUI" \
  -F "tag_name=v1.0.0-beta.2" \
  -F "name=v1.0.0-beta.2 - Expand/Collapse Quests + UI/UX Modernization" \
  -F "body=@RELEASE_NOTES_v1.0.0-beta.2.md" \
  -F "draft=false" \
  -F "prerelease=true"
```

---

## 📦 Links para Instalação Direta no Foundry

### Link do Manifesto (Para uso automático):
```
https://github.com/paulocunhadev/simple-quest-board/releases/latest/download/module.json
```

### Link do Download:
```
https://github.com/paulocunhadev/simple-quest-board/releases/tag/v1.0.0-beta.2
```

---

## 🔧 Configuração de Manifest URL

Para permitir instalação automática, edite o `module.json`:

**Opção A - Atualizar URL de manifesto:**
```json
{
  "id": "simple-quest-board",
  "title": "Simple Quest Board",
  "description": "Um quadro de missões simples e editável para o Mestre e visível para jogadores.",
  "version": "1.0.0-beta.2",
  "url": "https://github.com/paulocunhadev/simple-quest-board/releases/latest/download/module.json",
  "manifest": "https://github.com/paulocunhadev/simple-quest-board/releases/latest/download/module.json"
}
```

**Opção B - Adicionar download URL:**
```json
{
  "download": "https://github.com/paulocunhadev/simple-quest-board/releases/tag/v1.0.0-beta.2/simple-quest-board.zip"
}
```

---

## 📋 Passo a Passo para Instalação no Foundry

### Método A: Carregar via URL do Manifesto (Automático)

1. **No Foundry VTT:**
   - Acesse `Configurações` → `Módulos`

2. **Em "Manifest URL":**
   ```
   https://github.com/paulocunhadev/simple-quest-board/releases/latest/download/module.json
   ```

3. **Clique em "Carregar"**

4. **Aguarde o download automático**

5. **Reinicie o Foundry** quando solicitado

### Método B: Carregar Arquivo ZIP (Manual)

1. **Vá para:** https://github.com/paulocunhadev/releases/tag/v1.0.0-beta.2

2. **Baixe o arquivo:**
   - Clique em "Assets"
   - Baixe `simple-quest-board.zip`

3. **No Foundry VTT:**
   - Configurações → Módulos → Carregar Módulo...
   - Selecione o arquivo ZIP baixado

4. **Reinicie o Foundry** quando solicitado

---

## ✨ Recursos Disponíveis (v1.0.0-beta.2)

### 🎯 Funcionalidades Principais:

| Feature | Descrição | Status |
|---------|-----------|--------|
| Expand/Collapse Quests | Botão toggle para ocultar detalhes | ✅ Ativo |
| Glassmorphism UI | Efeitos de vidro com blur | ✅ Ativo |
| Animated Progress Bar | Barra com shine effect | ✅ Ativo |
| Notificações In-Game | Sistema WebSocket GM→Players | ✅ Ativo |
| Badge Recompensa Pendente | Indicador visual brilhante | ✅ Ativo |
| Templates de Missão Rápida | 4 templates pré-configurados | ✅ Ativo |
| Drag & Drop Reordering | Reordenar cards arrastando | ✅ Ativo |
| Drag & Drop Compendium | Adicionar itens do compêndio | ✅ Ativo |

### 🎨 UI/UX Modernization:

- ✨ Glassmorphism effects com backdrop-filter blur
- 🌊 Smooth transitions em todos os elementos
- 🎯 Enhanced hover effects com glow halo
- ⚡ Animated progress bar com shine effect
- 🎭 Status color theming nos títulos
- 🏷️ Tag lift hover effects
- 💫 Shake animation no botão delete

### 💾 Persistência:

- Estado de quests colapsadas salvo em `game.settings`
- Restaurado automaticamente ao reabrir o quadro
- Compatível com todas as funcionalidades existentes

---

## 🔗 Links Úteis

- **GitHub Repo:** https://github.com/paulocunhadev/simple-quest-board
- **Releases Page:** https://github.com/paulocunhadev/simple-quest-board/releases
- **Issue Tracker:** https://github.com/paulocunhadev/simple-quest-board/issues
- **Documentation:** `docs/` pasta no repositório

---

## 📊 Estatísticas da Release

| Métrica | Valor |
|---------|-------|
| Versão anterior | v1.0.0-beta.1 |
| Versão atual | v1.0.0-beta.2 |
| Arquivos adicionados | 13 novos arquivos |
| Linhas de código | +3155 linhas |
| Tamanho do manifesto | 846 bytes |

---

## 📝 Notas Importantes

### ⚠️ Atualização Requer Reinício

Após carregar a nova versão, **é necessário reiniciar o Foundry VTT** para que todas as funcionalidades ativas sejam carregadas.

### 💾 Dados Salvos

- ✅ Todas as missões criadas serão preservadas
- ✅ Configurações em `game.settings` manterão o estado
- ✅ Compêndio de macros `quest-board-macros` será carregado automaticamente
- ⚠️ Estado de quests colapsadas pode ser resetado (verifique documentação)

### 🔧 Compatibilidade

- **Minimum Foundry VTT version:** 14.x+
- **Verified:** 14.x
- **Namespace:** `simple-quest-board`

---

## 🤝 Contribuição

Esta é uma ferramenta open-source para facilitar a criação de aventuras RPG!

**Reportar Issues:** https://github.com/paulocunhadev/simple-quest-board/issues  
**Ver Código Fonte:** https://github.com/paulocunhadev/simple-quest-board

---

**Simple Quest Board v1.0.0-beta.2** - *Simples, elegante e poderoso* 🎲  
**Generated with [Claude Code](https://claude.com/claude-code)**
