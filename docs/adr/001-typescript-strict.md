# ADR-001: Usar TypeScript en modo strict en todo el proyecto

**Fecha**: 2026-12-20
**Estado**: Aceptado
**Decisores**: Diegogc-dev

## Contexto

Runebound tiene cliente (React), servidor (Fastify/Socket.IO), un motor de reglas y definiciones de cartas. Los mensajes viajan entre cliente y servidor (acciones, eventos, vistas de jugador) y un fallo de tipos en el motor produce partidas inconsistentes. Es un proyecto individual (TFM) que además busca aprender: conviene que el compilador atrape errores pronto.

## Opciones Consideradas

1. **JavaScript puro** — sin paso de tipos, pero errores en tiempo de ejecución y sin autocompletado fiable en un dominio con muchos tipos (cartas, acciones, estado).
2. **TypeScript no estricto** — adopción gradual, pero permite `any` implícito y `null` sin control: pierde gran parte del valor.
3. **TypeScript `strict`** — más fricción inicial, máxima seguridad.
4. **Lenguajes distintos por capa** (p. ej. Go o Rust en servidor) — más rendimiento, pero impide compartir motor y contratos.

## Decisión

Usar **TypeScript en modo `strict`** en cliente, servidor, motor y paquetes compartidos, con `noUncheckedIndexedAccess` activado (`tsconfig.base.json`). Sin `any` (regla ESLint `no-explicit-any`); se usa `unknown` + Zod en las fronteras.

## Justificación

- **Un único lenguaje** en todas las capas: el motor (`packages/engine`) se ejecuta idéntico en navegador (modo bot) y servidor (ver ADR-005, ADR-007).
- **Contratos compartidos**: los tipos de acciones y eventos se definen una vez en `packages/shared`.
- **Errores tempranos**: `strict` y `noUncheckedIndexedAccess` obligan a tratar `undefined` en accesos a arrays/mapas, habitual en estados de partida.
- **Coherencia con Zod** (ADR-015): validación en runtime en las fronteras, tipos estáticos dentro.

## Consecuencias

### Positivas

- Refactors seguros del motor y de los contratos.
- Mejor autocompletado y documentación implícita.
- Un solo conjunto de herramientas (lint, test, typecheck).

### Negativas

- Más verbosidad y curva de aprendizaje.
- `noUncheckedIndexedAccess` obliga a comprobaciones extra.
- Los tipos no validan datos externos: hace falta Zod en las fronteras.

## Referencias

- CLAUDE.md, secciones 2 y 6
- `tsconfig.base.json`, `eslint.config.js`
- ADR-004 (versión del compilador), ADR-015 (Zod)
