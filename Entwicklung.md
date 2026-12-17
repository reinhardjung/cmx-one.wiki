# Entwicklung

React 19 + HeroUI 3 im Browser, Node.js + PostgreSQL 16 auf dem Server, Anmeldung über Pocket ID (OIDC).

## Ohne Backend (Mock)

```sh
npm install
npx playwright install chromium   # einmalig für E2E
npm run dev                        # http://localhost:5173, simulierte Daten
```

## Mit Backend

```sh
npm run db:up                                   # PostgreSQL 16 in Docker, nur 127.0.0.1:55432
npm run build:server && CMX_DATABASE_URL=postgres://cmx@127.0.0.1:55432/cmx_dev npm run seed -w @cmx/server
npm run dev:server                              # API auf http://127.0.0.1:8080
npm run dev:backend -w @cmx/web                 # Web auf http://localhost:5173
```

## Prüfungen

```sh
npm run typecheck
npm test
npm run test:server
npm run test:e2e
npm run test:e2e:backend
```

## Struktur

| Ordner | Inhalt |
|---|---|
| `packages/contracts` | Verträge, Fachregeln, PDF |
| `packages/core` | Designsystem CMX Core |
| `apps/web` | Oberfläche |
| `apps/server` | Backend, SQL-Migrationen |
| `tests/` | Unit, Server, E2E |
| `deploy/` | Betrieb |
| `docs/` | Doku |

Regeln für Beiträge: `AGENTS.md`, `DEVELOPMENT-RULES.md`, `DESIGN-DECISIONS.md` im Repository.
