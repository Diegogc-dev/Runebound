# ADR-006: Definir las cartas como datos y registrar los efectos únicos por id

**Fecha**: 2026-12-21
**Estado**: Aceptado
**Decisores**: Diegogc-dev

> Nota: `packages/cards` existe pero está vacío; se llenará en la fase 1 (10-20 cartas originales).

## Contexto

Un TCG necesita decenas o cientos de cartas, y crecerá. Muchas comparten comportamiento (keywords comunes) y otras tienen efectos únicos. Las cartas se usan en el catálogo, el deckbuilder, la validación de mazos y las partidas. La base de datos o un seed deben poder cargarlas.

## Opciones Consideradas

1. **Una clase/función por carta con toda su lógica** — flexible, pero repite código, es difícil de listar y filtrar y mezcla datos con reglas.
2. **Cartas solo en base de datos** — editables en caliente, pero el motor no puede depender de IO y los tests necesitan un BD.
3. **Cartas como datos (objetos) + keywords implementadas una vez en el motor + registro de efectos únicos por id** — híbrido.
4. **DSL/scripting propio de efectos** — muy expresivo, pero costoso y sobredimensionado para el TFM.

## Decisión

Cada carta es un **objeto de datos** (coste, tipo, stats, keywords, habilidades) en `packages/cards`. Las **keywords comunes se implementan una vez en el motor**; los **efectos únicos se registran por id** en `cards`. `cards` depende de `engine`, nunca al revés.

## Justificación

- **Catálogo y deckbuilder gratis**: filtrar, listar y validar mazos es trabajar con datos.
- **Cartas nuevas baratas**: la mayoría son datos más keywords ya probadas.
- **Efectos únicos acotados**: la lógica especial vive en un sitio concreto y es testeable.
- **Motor puro**: no carga datos de BD (ADR-005); el seed puede volcar los datos a PostgreSQL (ADR-016) o mantenerlos como JSON versionado.

## Consecuencias

### Positivas

- Añadir una carta suele ser editar datos.
- Las mismas definiciones sirven a cliente, servidor y BD.
- Cada keyword se prueba una vez.

### Negativas

- Los efectos muy raros obligan a ampliar el registro o el motor.
- Hay que mantener la coherencia entre datos y ids de efecto (se requerirán tests o validación).
- Riesgo de que los datos se vuelvan un "mini lenguaje" difícil de entender si crecen sin control.

## Referencias

- CLAUDE.md, secciones 3 (Motor de reglas, Modelo de datos) y 4 (fase 1)
- ADR-005 (motor puro), ADR-016 (PostgreSQL + Prisma)
