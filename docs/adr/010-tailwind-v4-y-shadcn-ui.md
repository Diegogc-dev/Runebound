# ADR-010: Usar Tailwind CSS v4 y shadcn/ui para estilos y componentes de interfaz

**Fecha**: 2026-12-20
**Estado**: Aceptado
**Decisores**: Diegogc-dev

## Contexto

La interfaz necesita estilos coherentes y muchos componentes "de aplicación" (menús, formularios, diálogos, tablas del catálogo, filtros). El tablero de juego es distinto y se resuelve aparte (ADR-011). Se quiere velocidad, control del código y una apariencia propia, sin quedar atado a un sistema de diseño cerrado.

## Opciones Consideradas

1. **CSS / CSS Modules a mano** — control total, pero lento para muchas pantallas y difícil mantener consistencia.
2. **Librería de componentes cerrada (MUI, Chakra, Ant Design)** — rápida, pero apariencia difícil de personalizar y dependencia pesada.
3. **Tailwind CSS v4 + shadcn/ui** — utilidades en el markup; los componentes (basados en Radix) se copian al repositorio y son editables.
4. **Tailwind v3 con `tailwind.config`** — versión anterior, ya sustituida por la configuración en CSS de v4.

## Decisión

Usar **Tailwind CSS v4** (plugin `@tailwindcss/vite`, sin `tailwind.config`; el tema vive en `apps/web/src/index.css`) y **shadcn/ui** para menús, formularios y diálogos, con `cn()` en `apps/web/src/lib/utils.ts`, alias `@/` y `components.json`. **No se usa shadcn para el tablero.**

## Justificación

- **Propiedad del código**: shadcn copia los componentes al repo, así se adaptan al estilo del juego sin pelear con una librería.
- **Accesibilidad**: se apoya en primitivas Radix.
- **Velocidad**: Tailwind evita escribir CSS ad hoc y mantiene tokens consistentes.
- **Integración con Vite**: v4 se integra vía plugin, sin configuración JS adicional.

## Consecuencias

### Positivas

- Interfaz consistente y personalizable.
- Se añaden componentes a demanda con `pnpm dlx shadcn@latest add <comp>`.

### Negativas

- Markup con muchas clases utilitarias.
- Los componentes copiados hay que mantenerlos y actualizarlos a mano.
- Mezcla de dos mundos visuales: componentes shadcn en las pantallas y un tablero con estilo propio.

## Referencias

- CLAUDE.md, sección 2 (Estilos, Componentes UI)
- `apps/web/components.json`, `apps/web/src/index.css`
- ADR-008 (React + Vite), ADR-011 (tablero)
