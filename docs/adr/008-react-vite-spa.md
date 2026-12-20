# ADR-008: Usar React + Vite como SPA para el cliente (sin Next.js)

**Fecha**: 2026-12-20
**Estado**: Aceptado
**Decisores**: Diegogc-dev

## Contexto

El cliente es un juego interactivo con catálogo, deckbuilder, lobby y tablero. No necesita SEO ni renderizado en servidor. El backend es independiente (Fastify + Socket.IO, ADR-013, ADR-014). Se busca un ciclo de desarrollo rápido y un ecosistema amplio de componentes.

## Opciones Consideradas

1. **Next.js (React con SSR)** — SSR, routing y API routes, pero sus rutas serverless no mantienen WebSockets persistentes y el SSR no aporta nada a un juego.
2. **React + Vite (SPA)** — arranque y HMR rápidos, build simple, total control del enrutado y del estado.
3. **Vue / Svelte** — buenos frameworks, pero menor ecosistema para los componentes elegidos (shadcn/ui, dnd-kit) y se prefiere React por familiaridad y por su ecosistema.
4. **Motor gráfico (Phaser / PixiJS)** — ver ADR-011.

## Decisión

Usar **React 19 + Vite 8** como SPA en `apps/web`. Sin SSR ni Next.js.

## Justificación

- **Un juego no necesita SEO ni SSR**: Next añadiría complejidad sin beneficio.
- **Conexiones persistentes**: la SPA se conecta por Socket.IO a un backend propio con proceso persistente.
- **Vite**: HMR instantáneo, build rápido y es la base de Vitest (ADR-018), compartiendo configuración.
- **Ecosistema React**: shadcn/ui, dnd-kit, Motion y TanStack Query están pensados para React (ADR-010, ADR-011, ADR-012).

## Consecuencias

### Positivas

- Desarrollo ágil y despliegue estático sencillo (también empaquetable con Tauri, ADR-023).
- Un cliente ligero, que ejecuta el mismo motor para el modo bot.

### Negativas

- Sin SSR: el primer render depende de JavaScript (irrelevante para un juego).
- Routing, carga de datos y estructura se montan a mano (React Router, TanStack Query).
- Dependencia de la cadencia de cambios de React/Vite (versiones recientes).

## Referencias

- CLAUDE.md, sección 2 (Frontend) y "Descartado: Next.js"
- `apps/web/package.json`, `apps/web/vite.config.ts`
- ADR-009 a ADR-012 (resto del stack del cliente)
