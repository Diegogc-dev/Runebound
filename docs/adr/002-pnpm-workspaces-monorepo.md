# ADR-002: Usar un monorepo con pnpm workspaces

**Fecha**: 2026-12-20
**Estado**: Aceptado
**Decisores**: Diegogc-dev

## Contexto

El proyecto tiene dos aplicaciones (`apps/web`, `apps/server`) y tres paquetes que ambas consumen (`engine`, `cards`, `shared`). Hay reglas de dependencia estrictas: `engine` no puede importar nada de IO ni de las apps. Se trabaja en solitario y se quiere cambiar motor, contratos y UI en un mismo cambio sin publicar paquetes.

## Opciones Consideradas

1. **Varios repositorios** — aislamiento claro, pero sincronizar versiones del motor y contratos entre repos es costoso para una sola persona.
2. **Monorepo con pnpm workspaces** — dependencias `workspace:*`, instalación rápida y sin duplicados, sin herramientas extra.
3. **Monorepo con Turborepo o Nx** — caché de builds y orquestación de tareas, pero añade configuración y conceptos que hoy no hacen falta.
4. **npm/yarn workspaces** — funcional, pero pnpm es más estricto con dependencias fantasma y más eficiente en disco.

## Decisión

Usar **pnpm workspaces** (`apps/*`, `packages/*`), **sin Turborepo/Nx** salvo que el tiempo de build lo exija. Los paquetes internos se consumen con `workspace:*` y exponen su `src/index.ts` directamente (sin paso de build).

## Justificación

- **Cambios atómicos**: un PR toca motor, contratos y UI a la vez.
- **Rigor de dependencias**: el modo estricto de pnpm evita importar paquetes no declarados, lo que ayuda a respetar las reglas de arquitectura.
- **Simplicidad**: no hay pipeline de build para paquetes internos; Vite y Vitest transpilan el TypeScript directamente.
- **Un único `vitest run`** en la raíz cubre todos los paquetes (ADR-018).

## Consecuencias

### Positivas

- Un solo `pnpm install`, un solo lockfile, una sola configuración de lint y test.
- Refactors entre paquetes sin versionado.

### Negativas

- Los paquetes no se pueden publicar tal cual (exponen `.ts`).
- Si el proyecto crece, habrá que añadir caché de tareas (Turborepo) y se necesitará un ADR nuevo.
- Menos aislamiento: hay que vigilar a mano (lint) las reglas de dependencias.

## Referencias

- CLAUDE.md, sección 3 (estructura y reglas de dependencias)
- `pnpm-workspace.yaml`
- ADR-003 (pnpm y Node), ADR-005 (motor puro)
