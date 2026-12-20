# ADR-004: Usar TypeScript 7 para `tsc` y aliasar `typescript` a TS 6

**Fecha**: 2026-12-20
**Estado**: Aceptado
**Decisores**: Diegogc-dev

## Contexto

Queremos el compilador más reciente (TypeScript 7, `@typescript/native`) para `tsc --noEmit`. Pero `typescript-eslint` aún no soporta TS 7 y depende del paquete `typescript` y de su API de JavaScript. Es una decisión puntual y temporal, pero poco evidente: quien abra `package.json` verá dos "TypeScript" y se preguntará por qué.

## Opciones Consideradas

1. **Solo TypeScript 6** — todo compatible, pero se renuncia al compilador nativo de TS 7.
2. **Solo TypeScript 7** — rompe `typescript-eslint`, y con ello el lint de todo el monorepo.
3. **Ambos: `@typescript/native` (TS 7) para typecheck y `typescript` aliasado a `@typescript/typescript6`** — cada herramienta usa la versión que soporta.
4. **Desactivar las reglas de ESLint con tipos** — mantiene TS 7 pero pierde calidad de lint.

## Decisión

Declarar en `package.json` raíz `"@typescript/native": "npm:typescript@^7.0.2"` (lo usa `pnpm typecheck`) y `"typescript": "npm:@typescript/typescript6@^6.0.2"` (lo consumen `typescript-eslint` y herramientas que necesitan la API JS). El transpilado lo hacen Vite y Vitest, no `tsc`.

## Justificación

- Se aprovecha TS 7 donde importa (el typecheck) sin romper el lint.
- `tsc` solo comprueba tipos (`--noEmit`), así que usar dos versiones no afecta al código generado.
- La solución es reversible y de bajo coste: cuando `typescript-eslint` soporte TS ≥ 7.1, se elimina el alias.

## Consecuencias

### Positivas

- Typecheck con el compilador nativo y lint funcionando.
- Sin silenciar reglas ni dejar de usar las nuevas versiones.

### Negativas

- Confusión inicial: dos "TypeScript" en las dependencias.
- Posibles diferencias sutiles entre lo que ve el editor/ESLint (TS 6) y `tsc` (TS 7).
- Deuda técnica con fecha: hay que revisar el alias al actualizar `typescript-eslint`.

## Referencias

- CLAUDE.md, sección 2 (fila Lenguaje)
- `package.json` (raíz)
- ADR-001 (TypeScript strict), ADR-020 (ESLint)
- Cuando se quite el alias: marcar este ADR como Reemplazado/Deprecado, no borrarlo.
