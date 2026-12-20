# ADR-003: Fijar Node.js 26 (LTS) y pnpm como entorno de ejecución

**Fecha**: 2026-12-20
**Estado**: Aceptado
**Decisores**: Diegogc-dev

## Contexto

Todo el proyecto es TypeScript y corre sobre JavaScript: el servidor en Node y las herramientas (Vite, Vitest, ESLint) también. Hace falta que el entorno sea reproducible entre ordenadores (el juego se prueba entre dos PCs) y a lo largo del tiempo.

## Opciones Consideradas

1. **Node.js 26 (LTS)** — versión de soporte largo, ya instalada (v26.14.0).
2. **Versión LTS anterior (22/24)** — más rodada, pero desaprovecha lo instalado y acorta el soporte restante.
3. **Bun o Deno** — arranque rápido y TypeScript nativo, pero menor compatibilidad con el ecosistema elegido (Prisma, Fastify, Socket.IO, Better Auth) y más riesgo para el TFM.
4. **npm / yarn como gestor** en lugar de pnpm — ver ADR-002.

## Decisión

Usar **Node.js 26 LTS** y **pnpm 10.34.9**, fijados en `.nvmrc` (`26`), `engines` (`>=26`) y `packageManager` en `package.json`.

## Justificación

- **Soporte largo**: LTS reduce el riesgo de cambios incompatibles durante el desarrollo.
- **Compatibilidad**: es el runtime de referencia de Fastify, Socket.IO y Prisma; Bun/Deno añadirían incertidumbre sin beneficio claro para un juego por turnos.
- **Reproducibilidad**: `.nvmrc`, `engines` y `packageManager` hacen que cualquier máquina (o CI) use las mismas versiones.
- **Un solo runtime** para servidor y herramientas.

## Consecuencias

### Positivas

- Entornos consistentes entre máquinas y en la CI.
- Sin sorpresas por diferencias de versión de Node.

### Negativas

- Quien quiera ejecutar el proyecto necesita Node ≥ 26 (nvm/fnm) y pnpm.
- Hay que actualizar a mano las versiones fijadas al pasar a un nuevo LTS.
- `@types/node` está en la serie 24, no en la 26: puede faltar algún tipo reciente de la API de Node.

## Referencias

- CLAUDE.md, sección 2 (Runtime)
- `.nvmrc`, `package.json`
- ADR-002 (pnpm workspaces)
