# AGENTS.md — Runebound

Este fichero guía a los agentes de programación (Claude Code, Codex, Cursor…) en el proyecto. Es la fuente de verdad de las instrucciones; `CLAUDE.md` lo importa. Recoge las decisiones de tecnología y arquitectura. Si una decisión cambia, se actualiza aquí **antes** de cambiar el código.

## 1. Qué es el proyecto

**Runebound** es un TCG basado en Riftbound. Es un **juego de cartas coleccionables (TCG) jugable desde el ordenador** (navegador, y opcionalmente app de escritorio), con:

- Partidas 1 contra 1 **online en tiempo real** (y modo local contra un bot sencillo).
- Catálogo de cartas con filtros.
- Constructor de mazos y validación de mazos.
- Usuarios, mazos guardados e historial de partidas.

## 2. Stack tecnológico

| Capa                                          | Tecnología                                                                                                | Notas                                                                                                                                                                                                                                                                                                                                    |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lenguaje                                      | **TypeScript** (modo `strict`) en todo el proyecto                                                        | Un único lenguaje en cliente, servidor y motor. Instalado: TypeScript 7.x (`@typescript/native`) para `tsc --noEmit`; el transpilado lo hacen Vite/Vitest. El paquete `typescript` está aliasado a `@typescript/typescript6` (API de TS 6) porque typescript-eslint aún no soporta TS 7; cuando soporte TS ≥7.1 se puede quitar el alias |
| Runtime                                       | **Node.js 26 (LTS)**                                                                                      | Instalado: v26.14.0. Fijado en `.nvmrc` y `engines` (`>=26`). pnpm 10.34.9 (`packageManager`)                                                                                                                                                                                                                                            |
| Gestor de paquetes / monorepo                 | **pnpm workspaces**                                                                                       | Sin Turborepo/Nx salvo que haga falta                                                                                                                                                                                                                                                                                                    |
| Frontend                                      | **React + Vite** (SPA)                                                                                    | No Next.js: un juego no necesita SSR ni SEO                                                                                                                                                                                                                                                                                              |
| Enrutado cliente                              | **React Router**                                                                                          |                                                                                                                                                                                                                                                                                                                                          |
| Estilos                                       | **Tailwind CSS**                                                                                          | v4 vía plugin de Vite (`@tailwindcss/vite`), sin `tailwind.config`; tema en `apps/web/src/index.css`                                                                                                                                                                                                                                     |
| Componentes UI (menús, formularios, diálogos) | **shadcn/ui**                                                                                             | No se usa para el tablero. `components.json` + `cn()` en `apps/web/src/lib/utils.ts`; componentes con `pnpm dlx shadcn@latest add <comp>` desde `apps/web`. Alias `@/` → `apps/web/src`                                                                                                                                                  |
| Animaciones de cartas                         | **Motion** (antes Framer Motion)                                                                          |                                                                                                                                                                                                                                                                                                                                          |
| Drag & drop                                   | **dnd-kit**                                                                                               | Arrastrar cartas al tablero / al mazo                                                                                                                                                                                                                                                                                                    |
| Estado de cliente                             | **Zustand**                                                                                               | Estado de la partida recibido del servidor y estado de UI                                                                                                                                                                                                                                                                                |
| Datos del servidor (REST)                     | **TanStack Query**                                                                                        | Catálogo, mazos, perfil                                                                                                                                                                                                                                                                                                                  |
| Backend HTTP                                  | **Fastify**                                                                                               | API REST                                                                                                                                                                                                                                                                                                                                 |
| Tiempo real                                   | **Socket.IO**                                                                                             | Partidas online, salas, reconexión                                                                                                                                                                                                                                                                                                       |
| Validación / contratos                        | **Zod**                                                                                                   | Esquemas compartidos cliente ↔ servidor                                                                                                                                                                                                                                                                                                  |
| Base de datos                                 | **PostgreSQL**                                                                                            |                                                                                                                                                                                                                                                                                                                                          |
| ORM                                           | **Prisma**                                                                                                | Migraciones con `prisma migrate`                                                                                                                                                                                                                                                                                                         |
| Autenticación                                 | **Better Auth**                                                                                           | Email + contraseña; OAuth opcional                                                                                                                                                                                                                                                                                                       |
| Tests unitarios                               | **Vitest**                                                                                                | Prioridad máxima: el motor de reglas. Instalado: Vitest 5.x en la raíz del workspace (un único `vitest run` cubre todos los paquetes)                                                                                                                                                                                                    |
| Tests E2E                                     | **Playwright**                                                                                            | Flujos críticos: login, crear mazo, jugar partida                                                                                                                                                                                                                                                                                        |
| Calidad                                       | **ESLint + Prettier**                                                                                     | ESLint 10 flat config (`eslint.config.js`) + typescript-eslint + react-hooks; Prettier (`.prettierrc.json`). `pnpm lint`, `pnpm format`                                                                                                                                                                                                  |
| Entorno local                                 | **Docker Compose** (solo PostgreSQL)                                                                      |                                                                                                                                                                                                                                                                                                                                          |
| CI                                            | **GitHub Actions**                                                                                        | lint + typecheck + tests en cada PR                                                                                                                                                                                                                                                                                                      |
| Despliegue (opcional)                         | Por defecto todo en local con Docker Compose. Si se quiere jugar entre dos PCs: Railway / Render / Fly.io | No se publica; el backend necesita proceso persistente (WebSockets)                                                                                                                                                                                                                                                                      |
| Escritorio (opcional, fase final)             | **Tauri**                                                                                                 | Empaqueta la web como app de Windows                                                                                                                                                                                                                                                                                                     |

### Descartado o pospuesto (y por qué)

- **Next.js**: sus API routes/serverless no mantienen conexiones WebSocket persistentes; el juego es una SPA interactiva sin necesidad de SSR.
- **NestJS**: demasiada ceremonia para el tamaño del proyecto; Fastify es suficiente.
- **Phaser / PixiJS**: un juego de cartas se resuelve bien con DOM + CSS + Motion; un motor gráfico añade complejidad sin beneficio claro.
- **Colyseus**: válido, pero se prefiere Socket.IO para controlar explícitamente la información oculta por jugador.
- **Redis**: solo si se escala a varias instancias del servidor de juego.
- **Kubernetes / microservicios**: innecesario.
- **Electron**: si se quiere app de escritorio, Tauri (más ligero).

## 3. Arquitectura

### Estructura del monorepo

```
runebound/
├── apps/
│   ├── web/            # Cliente React + Vite (UI, tablero, deckbuilder)
│   └── server/         # Fastify (REST) + Socket.IO (partidas) + Prisma
├── packages/
│   ├── engine/         # Motor de reglas: TypeScript PURO, sin dependencias de IO
│   ├── cards/          # Definiciones de cartas (datos) + registro de efectos
│   └── shared/         # Tipos, esquemas Zod, contratos de eventos Socket.IO
├── docker-compose.yml  # PostgreSQL local
├── pnpm-workspace.yaml
├── tsconfig.base.json  # Opciones TS compartidas (strict); la extienden todos los paquetes
├── tsconfig.json       # Typecheck de todo el monorepo (`pnpm typecheck`)
├── vitest.config.ts    # Config única de Vitest: busca *.test.ts en packages/* y apps/* (jsdom por fichero con `// @vitest-environment jsdom`)
├── eslint.config.js    # ESLint (flat config) para todo el monorepo
├── AGENTS.md              # Instrucciones para agentes (fuente de verdad)
└── CLAUDE.md              # Notas de Claude Code; importa AGENTS.md
```

Reglas de dependencias (no romper):

- `engine` no importa nada de `apps/*`, ni React, ni Fastify, ni Prisma, ni Socket.IO.
- `cards` depende de `engine` (tipos y helpers de efectos).
- `shared` puede depender de `engine` para tipos; nunca al revés.
- `web` y `server` dependen de `engine`, `cards` y `shared`.

### Motor de reglas (`packages/engine`) — el corazón del proyecto

- **Funcional y determinista**: `applyAction(state, action) => { state, events }`. Sin efectos secundarios, sin `Date.now()`, sin `Math.random()`.
- **RNG con semilla** guardada en el estado (barajar, efectos aleatorios). Misma semilla + mismas acciones = misma partida → permite **replays** y tests reproducibles.
- **Acciones validadas**: `getLegalActions(state, playerId)` y `validateAction(state, action)`. El cliente solo muestra lo legal; el servidor rechaza lo ilegal.
- **Eventos**: cada acción produce eventos (`CardPlayed`, `UnitDamaged`…) que el cliente usa para animar.
- **Máquina de fases/turnos** explícita y **pila/cola de efectos** para resolver habilidades y respuestas.
- **Vista por jugador**: `getPlayerView(state, playerId)` oculta la mano y el mazo del rival. **Nunca** se envía el estado completo a un cliente.
- **Cartas data-driven**: cada carta es un objeto (coste, tipo, stats, keywords, habilidades). Las keywords comunes se implementan una vez en el motor; los efectos únicos se registran por id en `packages/cards`.

### Servidor (`apps/server`)

- **Autoritativo**: el estado real de la partida vive en el servidor. El cliente envía _intenciones_ (acciones); el servidor las valida con el motor, aplica y emite a cada jugador su vista + eventos.
- Partidas activas en memoria (un `Map` de salas). Al terminar se persisten resultado y log de acciones en PostgreSQL.
- Reconexión: el jugador vuelve a la sala y recibe su vista actual.
- REST (Fastify) para: auth, catálogo, CRUD de mazos, perfil, historial.
- Todos los payloads de entrada se validan con Zod.

### Cliente (`apps/web`)

- Pantallas: inicio, catálogo, constructor de mazos, lobby/matchmaking, partida, perfil.
- La UI de partida es una **proyección** del estado recibido: nunca calcula reglas por su cuenta (usa `getLegalActions` del motor para resaltar jugadas).
- Modo local (vs bot) ejecuta el mismo motor en el navegador.

### Modelo de datos (inicial)

`User` · `Card` (o cartas como JSON versionado en `packages/cards` + seed) · `Deck` · `DeckCard (deckId, cardId, quantity)` · `Match (players, winner, seed, startedAt, endedAt)` · `MatchAction (matchId, index, action JSON)`.

## 4. Plan por fases

1. **Monorepo + motor**: setup pnpm, TypeScript, Vitest. Motor con reglas mínimas (turnos, recursos, jugar unidad, combate, condición de victoria) y 10–20 cartas originales. Muy testeado.
2. **Tablero local**: UI de partida en React jugando hot-seat / contra bot simple.
3. **Catálogo y deckbuilder**: Fastify + Prisma + PostgreSQL, CRUD de mazos y validación de mazos con el motor.
4. **Multijugador online**: Socket.IO, salas, vistas por jugador, reconexión.
5. **Auth, historial y CI**: Better Auth, CI en GitHub Actions, despliegue solo si se quiere jugar entre dos ordenadores.
6. **Opcional**: replays, más cartas, Tauri para escritorio, Redis si se escala.

## 5. Comandos

> Disponibles hoy: `pnpm install`, `pnpm dev` (solo web por ahora), `pnpm build`, `pnpm test`, `pnpm test:watch`, `pnpm typecheck`, `pnpm lint`, `pnpm format`. El resto están previstos (server, Docker, Prisma):

```
pnpm install
docker compose up -d          # PostgreSQL local
pnpm dev                      # web + server en paralelo
pnpm test                     # Vitest en todos los paquetes
pnpm lint && pnpm typecheck
pnpm --filter server prisma migrate dev
```

## 6. Convenciones

- Código e identificadores en **inglés**; documentación, commits y explicaciones al usuario en **español**.
- TypeScript `strict`, sin `any` (usar `unknown` + Zod).
- Commits con Conventional Commits (`feat:`, `fix:`, `test:`…).
- Cada regla o keyword nueva del motor va acompañada de tests.
- **ADRs** en `docs/adr/` (índice en `docs/adr/README.md`, plantilla en `template.md`): documentan el _porqué_ de cada decisión de arquitectura. Toda decisión nueva o cambiada requiere un ADR, escrito antes de implementar. Los ADRs nunca se borran: se marcan como `Reemplazado por ADR-NNN` y se crea uno nuevo.
  - **ADRs en estado `Propuesto`**: cuando la decisión quede implementada (dependencia instalada y integrada, código o configuración funcionando en el repo), pasarlos a `Aceptado` en el mismo trabajo: cambiar `**Estado**` en el ADR, eliminar su nota de "aún sin implementar", moverlo de "Propuestos" a "Activos" en `docs/adr/README.md` y actualizar la fecha si procede. Si al implementarla se descubre que la decisión no se sostiene, no editar el ADR: crear uno nuevo que lo reemplace.

## 7. Cómo debe trabajar un agente en este proyecto

El objetivo también es **aprender** y **entender**, no solo obtener código:

- Explicar las decisiones de arquitectura y por qué se elige cada librería.
- No añadir dependencias sin justificarlas y sin actualizar este fichero si cambian el stack.
- Escribir tests para las funcionalidades importantes (siempre en el motor).
- Explicar los errores y cómo se han resuelto.
- No modificar partes del proyecto no relacionadas con la tarea.
- **Mantener este fichero al día**: siempre que se añada una funcionalidad, se instale o integre una herramienta/dependencia, o se haga cualquier otro cambio de consideración (arquitectura, estructura, comandos, convenciones, decisiones), actualizar el `AGENTS.md` si el cambio es importante, en el mismo trabajo y sin esperar a que se pida.
- **Mantener el `README.md` al día**: tras cada decisión o cambio que afecte a cómo se instala, se ejecuta, se prueba o se entiende el proyecto (instalar o actualizar una dependencia o herramienta, integrar un servicio, añadir o cambiar un comando de `package.json`, variables de entorno, requisitos previos, estructura, funcionalidades disponibles), el agente debe valorar si hace falta actualizar el `README.md` y, si es así, hacerlo en el mismo trabajo y sin esperar a que se pida. El README está pensado para alguien que llega nuevo: qué es Runebound, requisitos (Node, pnpm, Docker), cómo arrancarlo, comandos útiles, estructura del monorepo, estado actual y enlace a `docs/adr/`. Debe reflejar solo lo que funciona hoy, no lo previsto. No duplicar el detalle de decisiones (eso va en `AGENTS.md` y en los ADRs), y si el cambio no afecta a nada de lo anterior, no tocarlo.
