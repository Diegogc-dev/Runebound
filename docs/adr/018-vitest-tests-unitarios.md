# ADR-018: Usar Vitest para los tests unitarios y de integración

**Fecha**: 2026-12-20
**Estado**: Aceptado
**Decisores**: Diegogc-dev

## Contexto

La prioridad máxima de testing es el motor de reglas (ADR-005), con muchas pruebas pequeñas y deterministas. También se prueban stores, componentes React y el servidor. El cliente usa Vite (ADR-008) y todo el proyecto es TypeScript con ESM (ADR-001). Se quiere un solo comando para todo el monorepo.

## Opciones Consideradas

1. **Jest** — estándar y muy maduro, pero necesita configuración extra para TypeScript y ESM, y no comparte la configuración de Vite.
2. **Vitest** — nativo de Vite, ESM y TypeScript sin transformaciones adicionales, API compatible con Jest.
3. **`node:test` (runner nativo de Node)** — sin dependencias, pero con menos funciones (mocks, entorno DOM, ecosistema).
4. **Solo Playwright** — cubre flujos E2E, pero no sirve para miles de pruebas unitarias del motor.

## Decisión

Usar **Vitest** (v5), instalado en la raíz del workspace con un único `vitest.config.ts` que busca `*.test.ts` en `packages/*` y `apps/*`. Entorno Node por defecto y `jsdom` por fichero con `// @vitest-environment jsdom`. Comando: `pnpm test`.

## Justificación

- **Encaje con Vite**: mismas resoluciones y alias (`@/` → `apps/web/src`), sin duplicar configuración.
- **TypeScript y ESM nativos**: sin paso de build para los paquetes internos (ADR-002).
- **Rápido y con modo watch** (`pnpm test:watch`), ideal para iterar sobre reglas.
- **API familiar** (compatible con Jest), con ruta de migración si hiciera falta.

## Consecuencias

### Positivas

- Un único `vitest run` valida todo el monorepo.
- Tests del motor rápidos y sin mocks (funciones puras).

### Negativas

- Ecosistema algo más pequeño que el de Jest.
- Configuración única: si algún paquete necesita ajustes propios, habrá que usar proyectos de Vitest.
- `passWithNoTests` está activo mientras los paquetes están vacíos: conviene quitarlo cuando haya tests, para detectar suites perdidas.

## Referencias

- CLAUDE.md, secciones 2 y 6 (cada regla nueva lleva tests)
- `vitest.config.ts`
- ADR-005 (motor puro), ADR-019 (E2E)
