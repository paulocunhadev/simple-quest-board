# 📦 Guia de Upload Manual no GitHub Releases

## ✅ Arquivos Prontos para Upload

### 1. Module.json (Obrigatório!) ⭐

```
localização: D:/Project/simple-quest-board/module.json
tamanho: 846 bytes
versão: v1.0.0-beta.2
```

**Conteúdo:**
```json
{
  "id": "simple-quest-board",
  "title": "Simple Quest Board",
  "description": "Um quadro de missões simples e editável para o Mestre e visível para jogadores.",
  "version": "1.0.0-beta.2",
  "url": "https://github.com/paulocunhadev/simple-quest-board",
  "manifest": "https://github.com/paulocunhadev/releases/latest/download/module.json",
  "download": "https://github.com/paulocunhadev/releases/download/v1.0.0-beta.2/simple-quest-board.zip",
  "compatibility": {
    "minimum": "14",
    "verified": "14"
  },
  "socket": true,
  "esmodules": [ "scripts/quest-board.js" ],
  "styles": [ "styles/quest-board.css" ],
  "packs": [
    {
      "name": "quest-board-macros",
      "label": "Simple Quest Board - Macros",
      "path": "packs/quest-board-macros",
      "type": "Macro"
    }
  ]
}
```

### 2. Simple Quest Board ZIP (Opcional mas Recomendado)

Crie o arquivo ZIP manualmente contendo:
- `module.json` ← Obrigatório!
- `styles/quest-board.css`
- `scripts/quest-board.js`
- `templates/quest-board.hbs`
- `packs/quest-board-macros/*`

**Como criar o ZIP:**

1. No Windows, selecione os arquivos:
   ```
   D:/Project/simple-quest-board/module.json
   D:/Project/simple-quest-board/styles/quest-board.css
   D:/Project/simple-quest-board/scripts/quest-board.js
   D:/Project/simple-quest-board/templates/quest-board.hbs
   D:/Project/simple-quest-board/packs/quest-board-macros/*
   ```

2. Clique com botão direito → Enviar para → Pasta Arquivo Comprimido

3. Ou use o PowerShell:
   ```powershell
   Compress-Archive -Path "module.json,styles\*,scripts\*,templates\*.hbs" -DestinationPath ".\simple-quest-board.zip"
   ```

---

## 🚀 Passo a Passo no GitHub

### Passo 1: Publicar o Release

1. Acesse: https://github.com/paulocunhadev/releases/new
2. Preencha:
   - **Tag name:** `v1.0.0-beta.2`
   - **Release title:** `v1.0.0-beta.2 - Expand/Collapse Quests + UI/UX Modernization`
   - ✅ Marque **"Generate release notes"** (ele vai ler o CHANGELOG automaticamente)
3. Clique em **"Publish release"**

### Passo 2: Upload do Module.json

1. **Na página da release recém-criada**, clique em **"Create another file"** ou **"Upload asset"**

2. **Arraste o arquivo** `module.json` do projeto:
   ```
   D:/Project/simple-quest-board/module.json
   ```

3. Clique em **"Upload this file"**

### Passo 3: Upload do ZIP (Recomendado)

1. **Na mesma página da release**, clique em **"Create another file"**

2. **Arraste o arquivo ZIP** que você criou contendo todos os arquivos do módulo

3. Clique em **"Upload this file"**

### Passo 4: Verificar no Releases Page

Após fazer os uploads, o GitHub vai gerar automaticamente links como:
- https://github.com/paulocunhadev/releases/tag/v1.0.0-beta.2
- Download do ZIP (se adicionado)
- Arquivo module.json (obrigatório para instalação automática)

---

## 📋 Estrutura Recomendada do ZIP

```
simple-quest-board@v1.0.0-beta.2/
├── module.json                 ← Obrigatório! O Foundry precisa deste arquivo
├── styles/
│   └── quest-board.css         ← CSS com glassmorphism e animações
├── scripts/
│   └── quest-board.js          ← Lógica principal do módulo
├── templates/
│   └── quest-board.hbs         ← Template Handlebars para renderização
└── packs/                      ← Compêndio de macros
    └── quest-board-macros/     ← Macros salvas no compêndio
        ├── CURRENT             ← Ponteiro para o último arquivo MANIFEST
        ├── LOCK                ← Arquivo de bloqueio do compêndio
        ├── LOG                 ← Log de operações do compêndio
        └── MANIFEST-000002    ← Dados da última versão do compêndio
```

**Nota:** O arquivo `module.json` é **obrigatório**! Sem ele, o Foundry não pode baixar o módulo automaticamente.

---

## 🔗 Links Importantes para Usuários

Após fazer os uploads, compartilhe estes links com os usuários:

### Instalação Automática (Recomendado):
```
https://github.com/paulocunhadev/releases/latest/download/module.json
```

### Download Manual do ZIP (Se disponível):
```
https://github.com/paulocunhadev/releases/tag/v1.0.0-beta.2/simple-quest-board.zip
```

### Releases Page:
```
https://github.com/paulocunhadev/releases/tag/v1.0.0-beta.2
```

---

## ✅ Checklist de Upload Completo

Antes de considerar a release completa, verifique:

- [x] Release publicada no GitHub Releases page
- [ ] Module.json subido na release ⭐ **Obrigatório!**
- [ ] ZIP do módulo subido na release (Recomendado)
- [ ] Documentação completa disponível no repositório
- [ ] CHANGELOG.md e RELEASE_NOTES prontos
- [ ] Memória do projeto atualizada

---

## 🎯 Instalação no Foundry Após Upload

### Método A - Manifest URL (Automático):

1. No Foundry VTT: `Configurações → Módulos`
2. Em **"Manifest URL"** cole:
   ```
   https://github.com/paulocunhadev/releases/latest/download/module.json
   ```
3. Clique em **"Carregar"**
4. Reinicie o Foundry quando solicitado

### Método B - Carregar ZIP (Manual):

1. Vá para a releases page do GitHub
2. Baixe `simple-quest-board.zip` de "Assets"
3. No Foundry: `Configurações → Módulos → Carregar Módulo...`
4. Selecione o ZIP e clique em "Abrir"
5. Reinicie o Foundry quando solicitado

---

## 📊 O que os Usuários Vão Ver Após Instalar

### Para GMs:
- ✅ Botão `[+]` em cada missão para expandir/colapsar
- ✅ Efeitos de vidro (glassmorphism) em todos os cards
- ✅ Barra de progresso com animação suave
- ✅ Notificações automáticas no chat ao atualizar missões
- ✅ Badge brilhante para recompensas pendentes
- ✅ Templates de missão rápida para criar missões em segundos
- ✅ Drag & drop para reordenar e adicionar do compêndio

### Para Players:
- ✅ Interface moderna e limpa com glassmorphism
- ✅ Progress bar animada visualizando avanço
- ✅ Indicador de recompensas pendentes brilhantes
- ✅ Capacidade de arrastar items do compêndio para quests

---

## 📝 Documentação Disponível no Repositório

Toda a documentação está pronta e publicável no GitHub:

| Arquivo | Localização | Descrição |
|---------|-------------|-----------|
| CHANGELOG.md | `/docs/` | Histórico completo de mudanças |
| RELEASE_NOTES_v1.0.0-beta.2.md | Root | Release notes detalhadas |
| INSTALLATION_GUIDE.md | Root | Guia de instalação passo a passo |
| UPLOAD_INSTRUCTIONS.md | Root | Instruções específicas de upload |
| GUIDA_UPLOAD_GITHUB.md | Root | **Guia deste arquivo** (versão em português) |

---

## 🔧 Troubleshooting

### "Module.json não aparece na release"

1. Verifique se o módulo está sendo visualizado como uma lista de arquivos
2. Clique em **"Create another file"** ou **"Upload asset"**
3. Arraste novamente o arquivo `module.json`

### "Erro ao carregar no Foundry"

Verifique:
- Versão do Foundry v14.x+
- Console sem erros (F12)
- Cache limpo nas configurações do Foundry

### "Não vejo os assets na release"

1. Atualize a página da release
2. Ou limpe o cache de arquivos no GitHub
3. Ou recarregue o repositório no navegador

---

## 📧 Como Compartilhar com Outros Usuários

### Opção A: Link Direto (Melhor)
```
https://github.com/paulocunhadev/releases/latest/download/module.json
```
→ Usuário instala direto no Foundry clicando em "Carregar"

### Opção B: Instruções Passo a Passo

1. Envie o link do repositório: https://github.com/paulocunhadev/simple-quest-board
2. Anexe o arquivo `INSTALLATION_GUIDE.md`
3. Explique os dois métodos de instalação (Manifest URL e ZIP)

### Opção C: Link da Releases Page

```
https://github.com/releases/tag/v1.0.0-beta.2
```
→ Usuário baixa diretamente se preferir método manual

---

**Simple Quest Board v1.0.0-beta.2** - *Simples, elegante e poderoso* 🎲  
**Compatible com:** Foundry VTT v14.x+  
**Namespace:** `simple-quest-board`

---

*Pronto para publicar no GitHub Releases!* ✨  
*Generated with [Claude Code](https://claude.com/claude-code)*
