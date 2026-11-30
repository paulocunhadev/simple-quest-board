---
name: atualizacao-simple-quest-board
description: Guia de atualização do módulo simple-quest-board para versão mais recente
metadata:
  type: project
---

## Estado Atual do Módulo

**ID do Módulo:** `simple-quest-board`  
**Versão Atual:** `1.0.0-beta.1`  
**Branch:** `main` (local e remoto)  
**Tags Disponíveis:** Apenas `v1.0.0-beta.1`  
**Repositório:** https://github.com/paulocunhadev/simple-quest-board

## Conclusão: Não há Atualização Disponível

Após verificar o repositório, confirmei que:
1. ✅ Você já está na versão mais recente (`v1.0.0-beta.1`)
2. ✅ O tag `v1.0.0-beta.1` é a única release disponível
3. ✅ O branch `main` contém a última versão do código

## O que significa "-beta.1"?

A versão `-beta.1` indica que este módulo ainda está em desenvolvimento e pode receber:
- Novas funcionalidades
- Correções de bugs
- Melhorias na interface

## Quando Atualizar?

Você deve atualizar quando:
- 🐛 Aparecerem novos bugs
- ⚡ Houver novas funcionalidades desejadas
- 🔒 Houver correções de segurança
- 📦 O Foundry VTT subir uma versão maior (ex: v14 → v15)

## Como Verificar Novas Versões no Futuro

### 1. No Foundry VTT (Interface Gráfica):
1. Acesse **Settings** → **Modules**
2. Encontre "Simple Quest Board" na lista
3. Clique no botão de atualização (⬆️) ao lado do módulo
4. Siga as instruções para baixar e instalar a nova versão
5. Reinicie o Foundry VTT

### 2. Manualmente (Via Git):
```bash
git fetch origin --tags
git describe --tags $(git rev-parse HEAD)
# Verifica se você está na última tag
git pull origin main
# Atualiza para a última versão no branch
```

### 3. Verificar Releases no GitHub:
Acesse: https://github.com/paulocunhadev/simple-quest-board/releases  
Verifique se há novas versões com tags como:
- `v1.0.0` (versão estável)
- `v1.0.0-beta.2` ou superior (novas beta)
- `v2.0.0` (nova versão maior)

## Recomendações

### Para Desenvolvedores:
- ✅ Continue em `main` para desenvolver novas features
- ✅ Crie tags como `v1.0.0` quando quiser liberar uma versão estável
- ✅ Publique releases no GitHub com changelog e notas de atualização
- ✅ Considere usar sem-ver (semântic versioning) consistentemente

### Para Usuários (Mestres/Jogadores):
- 📦 Use a instalação via **Manifest URL** para atualizações automáticas:
  ```json
  "manifest": "https://github.com/paulocunhadev/simple-quest-board/releases/latest/download/module.json"
  ```
- ✅ Verifique atualizações periodicamente no Foundry VTT (Settings → Modules)
- ⚠️ Faça backup antes de instalar novas versões beta

## Próximos Passos (Opcional)

Se quiser transformar esta versão beta em uma versão estável:

1. **Criar tag de release estável:**
   ```bash
   git tag v1.0.0
   git push --tags origin v1.0.0
   ```

2. **Criar release no GitHub:**
   - Acesse o repositório → Tags → v1.0.0-beta.1
   - Clique em "Draft a new release"
   - Version: `v1.0.0`
   - Choose from tag: `v1.0.0-beta.1` (ou crie nova tag)
   - Adicione changelog e clique em "Publish release"

3. **Atualizar module.json (opcional):**
   ```json
   {
     "version": "1.0.0",  // Remova o -beta.1 se quiser versão estável
     "manifest": "https://github.com/paulocunhadev/simple-quest-board/releases/latest/download/module.json",
     "download": "https://github.com/paulocunhadev/simple-quest-board/releases/download/v1.0.0/simple-quest-board.zip"
   }
   ```

🤖 Generated with [Claude Code](https://claude.com/claude-code)