# ADR-024: Usar AGENTS.md como fuente única de instrucciones para agentes

**Fecha**: 2026-12-21
**Estado**: Propuesto
**Decisores**: Diegogc-dev

## Contexto

Las instrucciones del proyecto (stack, arquitectura, convenciones, reglas de trabajo) estaban solo en `CLAUDE.md`, que Claude Code lee por defecto. Otras herramientas de programación con IA (Codex, Cursor, Cline y similares) leen `AGENTS.md`, un fichero que se está convirtiendo en el estándar común. Si el proyecto quiere que cualquiera de estas herramientas siga las mismas reglas, necesita que las instrucciones estén accesibles desde `AGENTS.md`, sin duplicarlas.

## Opciones Consideradas

1. **`AGENTS.md` contiene todo y `CLAUDE.md` lo importa** con `@AGENTS.md`, añadiendo solo notas específicas de Claude Code — pros: una sola fuente de verdad que leen todas las herramientas; contras: hay que mover el contenido y actualizar las referencias.
2. **`CLAUDE.md` contiene todo y `AGENTS.md` es un resumen que lo referencia** — pros: cambio mínimo; contras: las herramientas que no siguen referencias no reciben las reglas completas, y el resumen puede desincronizarse.
3. **Duplicar el contenido en ambos ficheros** — pros: cada herramienta lee su fichero directamente; contras: dos copias que se desincronizan, justo lo que `CLAUDE.md` quiere evitar.

## Decisión

Elegimos la **opción 1**: `AGENTS.md` es la fuente de verdad y contiene las instrucciones completas. `CLAUDE.md` se reduce a un `@AGENTS.md` más las notas específicas de Claude Code.

## Justificación

- Una sola fuente de verdad: el contenido vive en un único sitio y todas las herramientas lo leen.
- `CLAUDE.md` sigue existiendo y Claude Code lo carga igual, así que no se pierde ninguna instrucción para Claude.
- Las secciones de `AGENTS.md` mantienen su numeración, de modo que las referencias "CLAUDE.md, sección N" de los ADR-001 a ADR-023 siguen apuntando a la sección correcta, ahora dentro de `AGENTS.md`.

## Consecuencias

### Positivas

- Codex, Cursor y otras herramientas siguen las mismas reglas que Claude Code.
- Un cambio de decisión se hace en un solo fichero.

### Negativas

- Las referencias "CLAUDE.md, sección N" de los ADR-001 a ADR-023 deben leerse como `AGENTS.md`. No se editan, porque los ADR no se modifican salvo para marcar su estado.
- Depende de que Claude Code resuelva la importación `@AGENTS.md`. Hay que comprobarlo al usarlo; si no funcionara, habría que volver a la opción 2 mediante un nuevo ADR que reemplace este.

## Referencias

- `AGENTS.md` y `CLAUDE.md` en la raíz del repositorio
- ADR-001 a ADR-023 (referencias a secciones de las instrucciones)
