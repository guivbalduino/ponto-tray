# VenceHoje Ponto

Aplicativo desktop de marcação de ponto pessoal (Electron + SQLite).

Roda na bandeja do sistema no Windows, com janela própria, backup local e sincronização opcional com Supabase.

## Requisitos

- Node.js 18+ (recomendado LTS)
- Windows (build e ícone de tray configurados para este SO)
- Ícones em `assets/`:
  - `icon.png` — janela e bandeja
  - `icon.ico` — instalador

## Instalação

```bash
npm install
```

## Desenvolvimento

```bash
# CSS (Tailwind) em modo watch, em outro terminal se for editar estilos
npm run css:watch

# Sobe o app
npm start
```

## Build (instalador Windows)

```bash
# Instalador NSIS (.exe)
npm run build

# Versão portátil (sem instalar)
npm run build:portable
```

Os artefatos saem em `dist/`.

O instalador usa `electron-builder` com `appId` `com.vencehoje.ponto` e produto **VenceHoje Ponto**.

## Scripts úteis

| Comando | Descrição |
|---------|-----------|
| `npm start` | Abre o app em Electron |
| `npm run css:build` | Gera `styles/styles.css` minificado |
| `npm run css:watch` | Rebuild do CSS ao salvar |
| `npm run lint` / `lint:fix` | ESLint |
| `npm run format` / `format:check` | Prettier |
| `npm run build` | CSS + instalador Windows |
| `npm run build:portable` | CSS + `.exe` portátil |

## Funcionalidades

- Registro diário: entrada, saída/volta almoço e saída
- Resumo do dia (horas, almoço, saldo) e saldo acumulado
- Resumo mensal com dias pendentes
- Autocomplete de horários (dia ou mês inteiro)
- Sugestões com base nos últimos 30 dias
- Feriados nacionais automáticos + feriados próprios (únicos ou recorrentes)
- Fechar: encerrar, minimizar para bandeja ou perguntar
- Backup/restauração em JSON
- Nuvem opcional (string PostgreSQL do Supabase, criptografada pelo Windows)

## Arquitetura

```
main.js      → processo principal (janela, tray, SQLite, IPC, nuvem)
preload.js   → bridge segura (`window.api`)
renderer.js  → UI e lógica da interface
index.html   → markup
styles/      → Tailwind (input.css → styles.css)
```

Dados locais ficam em `%APPDATA%/vencehoje-ponto/pontos.db` (caminho via `app.getPath('userData')`).

## Configuração da nuvem

Em **Configurações → Nuvem (Supabase)**, cole uma connection string no formato:

```text
postgresql://postgres.PROJETO:SENHA@host:6543/postgres
```

A string é guardada com `safeStorage` do Electron. A sincronização sobe os pontos locais e importa datas que ainda não existem no banco local.

## Licença

MIT
