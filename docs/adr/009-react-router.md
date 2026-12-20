# ADR-009: Usar React Router para el enrutado del cliente

**Fecha**: 2026-12-20
**Estado**: Aceptado
**Decisores**: Diegogc-dev

## Contexto

La SPA (ADR-008) tiene varias pantallas: inicio, catálogo, constructor de mazos, lobby/matchmaking, partida y perfil. Hace falta enrutado en cliente con URLs navegables (por ejemplo, una sala o un mazo concreto) y rutas protegidas por autenticación.

## Opciones Consideradas

1. **React Router** — estándar de facto, maduro, flexible; funciona bien en modo SPA.
2. **TanStack Router** — tipado de rutas muy fuerte, pero más reciente y más conceptos nuevos para el proyecto.
3. **Enrutado propio con estado (sin librería)** — sin dependencia, pero se pierden URLs, historial del navegador y deep links.
4. **Next.js routing** — descartado con Next.js (ADR-008).

## Decisión

Usar **React Router** (v8 instalado) en modo SPA.

## Justificación

- **Suficiente y conocido**: cubre rutas anidadas, parámetros y redirecciones para proteger pantallas.
- **Mínima ceremonia**: encaja con una SPA sin SSR.
- **Documentación y ejemplos abundantes**, lo que ayuda en un proyecto de aprendizaje.
- Se integra bien con TanStack Query (ADR-012) y con la autenticación (ADR-017).

## Consecuencias

### Positivas

- URLs compartibles para salas y mazos.
- Navegación y historial del navegador funcionando.

### Negativas

- Menos seguridad de tipos en rutas y parámetros que TanStack Router.
- React Router ha cambiado mucho entre versiones mayores: hay que fijar y leer las notas de migración.

## Referencias

- CLAUDE.md, sección 2 (Enrutado cliente)
- `apps/web/package.json`
- ADR-008 (SPA), ADR-012 (datos REST)
