# ADR-012: Usar Zustand para el estado de cliente y TanStack Query para datos REST

**Fecha**: 2026-12-20
**Estado**: Aceptado
**Decisores**: Diegogc-dev

## Contexto

El cliente maneja dos tipos de estado muy distintos:

- **Estado de la partida y de UI**: llega por Socket.IO, cambia con cada acción y debe repartirse por muchos componentes del tablero.
- **Datos del servidor vía REST** (catálogo, mazos, perfil): se piden, se cachean, se invalidan al editar.

Mezclarlos en una sola herramienta suele producir código confuso.

## Opciones Consideradas

1. **React Context + `useState`** — sin dependencias, pero provoca re-renders amplios en actualizaciones frecuentes y no resuelve caché de datos remotos.
2. **Redux Toolkit para todo** — maduro y con buenas DevTools, pero más boilerplate.
3. **Zustand (cliente) + TanStack Query (servidor)** — cada herramienta para su problema.
4. **Solo TanStack Query** — resuelve datos remotos, pero no el estado local de partida/UI.

## Decisión

Usar **Zustand** para el estado de la partida recibido del servidor y el estado de UI, y **TanStack Query** para los datos REST (catálogo, mazos, perfil).

## Justificación

- **Separar tipos de estado**: el estado remoto cacheable (Query) no se mezcla con el estado reactivo de la partida (Zustand).
- **Zustand**: API mínima, TypeScript cómodo, suscripción selectiva a trozos del store (menos re-renders en el tablero), sin Provider.
- **TanStack Query**: caché, reintentos, invalidación y estados de carga/error sin escribirlos a mano.
- **Coherencia con ADR-007**: la UI es una proyección del estado recibido; un store simple basta.

## Consecuencias

### Positivas

- Menos código de infraestructura de estado.
- Tests de stores más sencillos (sin Provider).

### Negativas

- Dos librerías que aprender, y hay que decidir bien dónde vive cada dato.
- Menos convenciones impuestas que Redux: requiere disciplina para no abusar del store.
- Si el estado de cliente creciera mucho, se podría replantear con un ADR nuevo.

## Referencias

- CLAUDE.md, sección 2 (Estado de cliente, Datos del servidor)
- `apps/web/package.json` (`zustand`, `@tanstack/react-query`)
- ADR-007 (vista por jugador), ADR-013 (REST)
