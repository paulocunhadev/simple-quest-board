# 📦 Instruções de Upload - Simple Quest Board v1.0.0-beta.2

## ⚠️ Importantes: Upload Manual do Arquivo de Release

Devido a limitações técnicas, **precisa ser feito manualmente** no site do GitHub:

---

## ✅ Passo 1: Publicar a Release (Já foi feito o código)

1. Acesse: https://github.com/paulocunhadev/releases/new
2. Preencha:
   - **Tag name:** `v1.0.0-beta.2`
   - **Release title:** `v1.0.0-beta.2 - Expand/Collapse Quests + UI/UX Modernization`
   - ✅ Marque **"Generate release notes"**
3. Clique em **"Publish release"**

---

## ✅ Passo 2: Upload do module.json (Obrigatório!)

### Como Fazer no Site GitHub:

1. **Vá para a release recém-criada**
   ```
   https://github.com/paulocunhadev/releases/tag/v1.0.0-beta.2
   ```

2. **Clique em "Create another file"** ou **"Upload asset"**

3. **Arraste o arquivo** `module.json` do projeto:
   - Localização do arquivo: `D:/Project/simple-quest-board/module.json`
   - Nome no upload: `simple-quest-board@v1.0.0-beta.2.module.json` (opcional)

4. **Clique em "Upload this file"**

**Importante:** O module.json precisa estar na release para que o Foundry possa baixar automaticamente!

---

## ✅ Passo 3: Upload do ZIP (Opcional, mas recomendado!)

### Como Fazer no Site GitHub:

1. **Na mesma página da release**, clique em **"Create another file"**

2. **Arraste o arquivo** `simple-quest-board.zip` que contém:
   - `module.json`
   - `styles/quest-board.css`
   - `scripts/quest-board.js`
   - `templates/*.hbs`
   - `packs/quest-board-macros/*` (se existir)

3. **Clique em "Upload this file"**

**Nota:** Se não tiver o ZIP, pode simplesmente não adicionar este arquivo e os usuários podem instalar apenas pelo module.json!

---

## 📋 Estrutura do ZIP Recomendada

O módulo deve conter:

```
simple-quest-board@v1.0.0-beta.2/
├── module.json                 ← Obrigatório!
├── styles/
│   └── quest-board.css         ← CSS com glassmorphism
├── scripts/
│   └── quest-board.js          ← Lógica principal
├── templates/
│   └── quest-board.hbs         ← Template Handlebars
└── packs/                      ← Opcional (se houver)
    └── quest-board-macros/      ← Macros do compêndio
```

---

## 🎯 Alternativa: Criar ZIP no Foundry

Se não quiser criar o ZIP manualmente:

1. No GitHub Releases page, **deixe sem arquivo ZIP**
2. O Foundry pode instalar apenas via Manifest URL
3. Usuários podem fazer download manual de arquivos individuais se necessário

---

## 🔗 Links Úteis

### GitHub Releases Page:
```
https://github.com/paulocunhadev/releases/new?tag_name=v1.0.0-beta.2
```

### Current Release (após publicar):
```
https://github.com/paulocunhadev/releases/tag/v1.0.0-beta.2
```

### Module.json para upload:
```
D:/Project/simple-quest-board/module.json
```

---

## ✨ Após Fazer os Uploads

Após publicar a release e fazer os uploads do module.json (e opcionalmente ZIP):

### Usuários podem instalar diretamente no Foundry usando:

#### Método A - Manifest URL (Recomendado):
```
https://github.com/paulocunhadev/releases/latest/download/module.json
```

#### Método B - Download Direto (se tiver ZIP):
```
https://github.com/paulocunhadev/releases/tag/v1.0.0-beta.2/simple-quest-board.zip
```

---

## 📊 Checklist de Upload

Antes de considerar a release completa:

- [ ] Release publicada no GitHub Releases page
- [ ] module.json subido na release ⭐ (Obrigatório!)
- [ ] ZIP do módulo subido na release (Opcional)
- [ ] Teste de instalação usando Manifest URL
- [ ] Verificação que o Foundry carrega corretamente

---

## 🎯 Como Testar a Instalação

### Para você mesmo:

1. **No Foundry VTT:** `Configurações → Módulos`

2. **Em "Manifest URL" cole:**
   ```
   https://github.com/paulocunhadev/releases/latest/download/module.json
   ```

3. **Clique em "Carregar"**

4. **Verifique se carrega sem erros** no console (F12)

5. **Reinicie o Foundry** e teste criar uma nova missão

---

## 💡 Dica: Usar GitHub Desktop

Se quiser fazer tudo automaticamente via GitHub Desktop:

1. Instale [GitHub Desktop](https://desktop.github.com/)
2. Faça login com sua conta GitHub
3. Vá para **Releases → New Release**
4. Preencha as informações
5. No campo **"Assets"**, clique em **"Add an attachment"**
6. Arraste o `module.json` e o ZIP (se houver)
7. Clique em **"Publish release"**

---

## 📝 Resumo Rápido

### O que precisa ser feito no site do GitHub:

1. ✅ **Publicar a release** v1.0.0-beta.2
2. ⭐ **Upload do module.json** (obrigatório para instalação automática)
3. ⚠️ **Upload do ZIP** (recomendado, mas opcional)

### Links importantes:

- **GitHub Releases:** https://github.com/paulocunhadev/releases/new?tag_name=v1.0.0-beta.2
- **Module.json local:** D:/Project/simple-quest-board/module.json

---

## 🤖 Próximos Passos (Após Uploads)

Após fazer os uploads, você poderá:

1. Compartilhar o link de Manifest URL com usuários
2. Usuários instalarem diretamente no Foundry via "Carregar"
3. Testar notificações in-game e todas as funcionalidades
4. Publicar anúncios em fóruns ou comunidades

---

**Simple Quest Board v1.0.0-beta.2** - *Simples, elegante e poderoso* 🎲

---

*Generated with [Claude Code](https://claude.com/claude-code)*
