# Architecture Decision Records (ADR)

Aquí se documenta el **porqué** de las decisiones de arquitectura de Runebound: qué se eligió, qué alternativas se descartaron y qué compromisos se aceptaron. Para el **qué** y el **cómo** vigente, ver `AGENTS.md`.

## Reglas

- Un fichero por decisión: `docs/adr/NNN-slug.md`, a partir de [`template.md`](template.md).
- ~1 página. Se explica el porqué, no cómo configurar la herramienta.
- **Nunca se borran.** Si una decisión cambia, el ADR antiguo pasa a `Reemplazado por ADR-NNN` y se crea uno nuevo con `**Reemplaza**: ADR-NNN`.
- Se escriben **antes** de implementar y se revisan en el PR.
- Se crea un ADR cuando la decisión afecta a varias partes del proyecto o es difícil de revertir. No para nombres de variables, bugs ni actualizaciones menores.
- Estados: `Propuesto` · `Aceptado` · `Deprecado` · `Reemplazado`.
- Se pueden referenciar desde el código y los commits (`feat: ... (ADR-014)`).

## Activos (Aceptados)

| ADR                                                      | Decisión                                                    |
| -------------------------------------------------------- | ----------------------------------------------------------- |
| [001](001-typescript-strict.md)                          | TypeScript en modo strict en todo el proyecto               |
| [002](002-pnpm-workspaces-monorepo.md)                   | Monorepo con pnpm workspaces                                |
| [003](003-nodejs-26-lts-y-pnpm.md)                       | Node.js 26 LTS y pnpm fijados                               |
| [004](004-typescript-7-con-alias-typescript6.md)         | TypeScript 7 para `tsc`, `typescript` aliasado a TS 6       |
| [005](005-motor-de-reglas-puro-y-determinista.md)        | Motor de reglas puro, funcional y determinista              |
| [006](006-cartas-data-driven-con-registro-de-efectos.md) | Cartas como datos + registro de efectos únicos              |
| [008](008-react-vite-spa.md)                             | React + Vite como SPA (sin Next.js)                         |
| [009](009-react-router.md)                               | React Router para el enrutado                               |
| [010](010-tailwind-v4-y-shadcn-ui.md)                    | Tailwind CSS v4 + shadcn/ui                                 |
| [011](011-tablero-con-dom-motion-y-dnd-kit.md)           | Tablero con DOM/CSS, Motion y dnd-kit (sin motor gráfico)   |
| [012](012-zustand-y-tanstack-query.md)                   | Zustand (cliente) + TanStack Query (REST)                   |
| [015](015-zod-contratos-compartidos.md)                  | Zod para validación y contratos compartidos                 |
| [018](018-vitest-tests-unitarios.md)                     | Vitest para tests unitarios y de integración                |
| [020](020-eslint-y-prettier.md)                          | ESLint (flat config) + Prettier                             |
| [021](021-docker-compose-y-despliegue-local-first.md)    | Docker Compose solo para PostgreSQL, despliegue local-first |

## Propuestos (decididos en AGENTS.md; implementación pendiente de verificar o aún sin implementar)

| ADR                                                        | Decisión                                                                 |
| ---------------------------------------------------------- | ------------------------------------------------------------------------ |
| [024](024-agents-md-como-fuente-unica-de-instrucciones.md) | `AGENTS.md` como fuente única de instrucciones; `CLAUDE.md` la importa   |
| [007](007-servidor-autoritativo-y-vista-por-jugador.md) | Servidor autoritativo + vista por jugador |
| [013](013-fastify-para-la-api-rest.md)                  | Fastify para la API REST (sin NestJS)     |
| [014](014-socketio-para-tiempo-real.md)                 | Socket.IO para tiempo real (sin Colyseus) |
| [016](016-postgresql-y-prisma.md)                       | PostgreSQL + Prisma                       |
| [017](017-better-auth.md)                               | Better Auth para la autenticación         |
| [019](019-playwright-tests-e2e.md)                      | Playwright para tests E2E                 |
| [022](022-github-actions-ci.md)                         | GitHub Actions como CI                    |
| [023](023-tauri-para-escritorio.md)                     | Tauri para escritorio (opcional)          |

## Deprecados

_Ninguno todavía._

## Reemplazados

_Ninguno todavía._
