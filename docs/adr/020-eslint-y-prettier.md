# ADR-020: Usar ESLint (flat config) y Prettier para la calidad de código

**Fecha**: 2026-12-20
**Estado**: Aceptado
**Decisores**: Diegogc-dev

## Contexto

Un solo desarrollador, con ayuda de IA, genera mucho código. Conviene automatizar el estilo y detectar errores típicos (variables sin usar, `any`, mal uso de hooks de React). Además, el estilo no debe discutirse ni mezclarse con la lógica en las revisiones. La regla "sin `any`" (ADR-001) debe aplicarse automáticamente.

## Opciones Consideradas

1. **Solo el compilador (`tsc`)** — detecta tipos, pero no estilo ni muchos errores de lógica.
2. **ESLint + Prettier** — ESLint para corrección, Prettier para formato, con `eslint-config-prettier` para evitar conflictos.
3. **Biome** — una sola herramienta rápida (lint + formato), pero con menos reglas y menos soporte para plugins como `react-hooks` y `typescript-eslint`.
4. **ESLint con reglas de estilo (sin Prettier)** — una sola herramienta, pero más lenta y con formato menos consistente.

## Decisión

Usar **ESLint 10 con flat config** (`eslint.config.js`) + `typescript-eslint` + `eslint-plugin-react-hooks`, y **Prettier** (`.prettierrc.json`) para el formato, con `eslint-config-prettier` para desactivar reglas en conflicto. Comandos: `pnpm lint`, `pnpm lint:fix`, `pnpm format`.

## Justificación

- **Cada herramienta, su trabajo**: ESLint busca errores; Prettier formatea sin debate.
- **Reglas que protegen decisiones**: `no-explicit-any` en error, y `react-hooks` en el cliente.
- **Una configuración para todo el monorepo**, con entornos distintos (navegador/Node) por carpeta.
- **Ecosistema**: `typescript-eslint` es el estándar para TypeScript.

## Consecuencias

### Positivas

- Estilo uniforme y errores comunes detectados antes del PR.
- Revisión de código centrada en la lógica.

### Negativas

- Dos herramientas que configurar y mantener alineadas.
- `typescript-eslint` limita la versión de TypeScript (ver ADR-004).
- Las reglas estrictas pueden resultar molestas al prototipar.

## Referencias

- CLAUDE.md, secciones 2 y 6
- `eslint.config.js`, `.prettierrc.json`
- ADR-001, ADR-004
