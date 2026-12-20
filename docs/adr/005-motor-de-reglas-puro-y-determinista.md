# ADR-005: Implementar el motor de reglas como TypeScript puro, funcional y determinista

**Fecha**: 2026-12-21
**Estado**: Aceptado
**Decisores**: Diegogc-dev

> Nota: el paquete `packages/engine` existe pero está vacío (solo `index.ts`); la implementación corresponde a la fase 1 del plan.

## Contexto

Las reglas son el corazón del juego y la parte con más tests. Deben ejecutarse en tres sitios: el servidor (autoritativo), el navegador (modo local contra bot) y los tests. Se quiere poder reproducir partidas (replays) y depurar un bug a partir de una secuencia de acciones.

## Opciones Consideradas

1. **Lógica mezclada con servidor/UI** (handlers de Socket.IO, componentes) — rápido de empezar, imposible de testear y de reutilizar.
2. **Motor orientado a objetos con estado mutable** — natural para juegos, pero difícil de reproducir, clonar y comparar.
3. **Motor funcional puro: `applyAction(state, action) => { state, events }`** con RNG con semilla guardada en el estado.
4. **Event sourcing completo** como arquitectura general — potente, pero excesivo para el alcance.

## Decisión

El motor es un paquete de **TypeScript puro sin dependencias de IO** (`packages/engine`): funciones puras sobre un estado inmutable, sin `Date.now()` ni `Math.random()`, con **RNG con semilla** en el estado. API prevista: `applyAction`, `getLegalActions`, `validateAction`, `getPlayerView`.

## Justificación

- **Determinismo**: misma semilla y mismas acciones dan la misma partida, lo que permite replays (`MatchAction` en la BD) y tests reproducibles.
- **Reutilización**: el mismo código corre en cliente y servidor (ADR-001, ADR-007).
- **Testabilidad**: funciones puras sin mocks; las pruebas del motor son la prioridad máxima.
- **Eventos como salida**: la UI anima a partir de `events` sin calcular reglas.
- **Aislamiento**: la regla "engine no importa apps ni librerías de IO" se puede vigilar con lint.

## Consecuencias

### Positivas

- Reglas verificables con Vitest, sin servidor ni navegador.
- Replays y reproducción de bugs gratuitos.
- Servidor y cliente no pueden divergir en reglas.

### Negativas

- Más disciplina: nada de atajos con aleatoriedad o fechas dentro del motor.
- Copiar/actualizar estado de forma inmutable puede ser verboso (y costoso si el estado crece).
- Diseñar bien fases, pila de efectos y respuestas desde el principio es difícil de corregir después.

## Referencias

- CLAUDE.md, sección 3 (Motor de reglas)
- ADR-006 (cartas data-driven), ADR-007 (servidor autoritativo), ADR-018 (Vitest)
