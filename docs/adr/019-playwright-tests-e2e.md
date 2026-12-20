# ADR-019: Usar Playwright para los tests E2E

**Fecha**: 2026-12-21
**Estado**: Propuesto
**Decisores**: Diegogc-dev

> Nota: Playwright aún no está instalado; se añadirá cuando existan los flujos a cubrir (login, mazos, partida).

## Contexto

Los tests unitarios (ADR-018) no comprueban que cliente, servidor, base de datos y WebSockets funcionen juntos. Los flujos críticos son: iniciar sesión, crear un mazo y jugar una partida (que implica dos jugadores a la vez, lo que complica las pruebas). Se necesita una herramienta fiable y poco frágil.

## Opciones Consideradas

1. **Cypress** — buena experiencia de desarrollo, pero limitado para probar dos usuarios/pestañas simultáneas.
2. **Playwright** — multi-navegador y multi-contexto (dos jugadores en una prueba), esperas automáticas, trazas.
3. **Selenium / WebdriverIO** — válido y maduro, pero más verboso y lento de configurar.
4. **Sin E2E** — menos mantenimiento, pero los fallos de integración se detectarían a mano.

## Decisión

Usar **Playwright** para los tests E2E de los flujos críticos: login, crear mazo y jugar una partida.

## Justificación

- **Multi-contexto**: se pueden simular dos jugadores con sesiones separadas en el mismo test, esencial para un juego 1v1.
- **Esperas automáticas** y herramientas de depuración (trazas, vídeo) que reducen tests inestables.
- **Mismo lenguaje (TypeScript)** y ejecución en CI (ADR-022).
- Complementa, no sustituye, a Vitest: pocas pruebas E2E, muchas unitarias.

## Consecuencias

### Positivas

- Confianza en los flujos completos antes de integrar.
- Reproducción de errores de integración con trazas.

### Negativas

- Tests más lentos y con más mantenimiento que los unitarios.
- Requieren servidor, BD y datos de prueba levantados (más complejidad en CI).
- Descarga de navegadores y consumo de recursos.

## Referencias

- CLAUDE.md, sección 2 (Tests E2E)
- ADR-018 (Vitest), ADR-022 (CI)
