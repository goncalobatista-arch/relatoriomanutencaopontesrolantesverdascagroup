# Manutenção Corretiva — Pontes Rolantes (PWA)

App de registo de manutenções corretivas de pontes rolantes — Verdasca Group.

## Ficheiros

| Ficheiro | Descrição |
|---|---|
| `index.html` | App principal |
| `manifest.json` | Configuração PWA |
| `sw.js` | Service Worker (cache offline) |
| `icon-192.png` | Ícone 192×192 |
| `icon-512.png` | Ícone 512×512 |
| `favicon.png` | Favicon |

## Como publicar no GitHub Pages

1. Cria um repositório novo no GitHub (ex: `pontes-rolantes`)
2. Faz upload de todos estes ficheiros para a raiz do repositório
3. Vai a **Settings → Pages**
4. Em **Source**, seleciona `Deploy from a branch`
5. Escolhe o branch `main` e a pasta `/ (root)`
6. Clica **Save**
7. A app fica disponível em `https://[teu-utilizador].github.io/pontes-rolantes/`

## Instalar no telemóvel

**Android (Chrome):** Abre o URL → aparece banner "Instalar app" → aceita  
**iPhone (Safari):** Abre o URL → partilhar → "Adicionar ao ecrã de início"

## Funcionalidades

- Registo de OS em 3 passos
- Histórico com pesquisa
- Export PDF de todas as OS
- Funciona offline (Service Worker)
- Dados guardados localmente (localStorage)
