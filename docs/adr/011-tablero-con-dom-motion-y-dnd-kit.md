# ADR-011: Construir el tablero con DOM/CSS, Motion y dnd-kit (sin motor gráfico)

**Fecha**: 2026-12-20
**Estado**: Aceptado
**Decisores**: Diegogc-dev

## Contexto

El tablero muestra cartas, zonas, manos y recursos; se animan jugadas y daño y se arrastran cartas a zonas o al mazo. Es un juego por turnos con pocos elementos en pantalla a la vez y mucho texto (nombres, costes, habilidades), no un juego de acción con miles de sprites.

## Opciones Consideradas

1. **Phaser** — motor 2D completo, pero orientado a juegos de acción; texto y accesibilidad son incómodos.
2. **PixiJS** — render WebGL rápido, pero obliga a reimplementar layout, texto, hover y accesibilidad.
3. **DOM + CSS + Motion + dnd-kit** — las cartas son componentes React; animación declarativa y drag & drop accesible.
4. **Canvas 2D propio** — control total, pero mucho trabajo para un beneficio mínimo.

## Decisión

Montar el tablero con **componentes React (DOM/CSS)**, animaciones con **Motion** (antes Framer Motion) y drag & drop con **dnd-kit**. Sin Phaser ni PixiJS.

## Justificación

- **Encaja con el tipo de juego**: pocos elementos, mucho texto; el DOM lo resuelve bien.
- **Una sola tecnología**: el tablero es React como el resto de la app y reutiliza Tailwind.
- **Animación de eventos**: el motor emite eventos (`CardPlayed`, `UnitDamaged`…) que se traducen en animaciones declarativas con Motion.
- **dnd-kit**: drag & drop accesible (teclado y táctil) y pensado para React.
- **Menos complejidad**: un motor gráfico sumaría otro modelo de render sin beneficio claro.

## Consecuencias

### Positivas

- Desarrollo y depuración con las herramientas del navegador.
- Texto nítido, accesible y fácil de maquetar.
- Compatible con empaquetado en Tauri (ADR-023).

### Negativas

- Rendimiento limitado si hubiera muchísimos elementos animados a la vez (no esperado).
- Efectos visuales avanzados (partículas, shaders) serían más difíciles.
- Si se quisiera un salto visual grande, habría que reevaluar y escribir un ADR que reemplace a este.

## Referencias

- CLAUDE.md, sección 2 y "Descartado: Phaser / PixiJS"
- `apps/web/package.json` (`motion`, `@dnd-kit/core`)
- ADR-005 (eventos del motor), ADR-010 (estilos)
