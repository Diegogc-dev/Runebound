# ADR-014: Usar Socket.IO para las partidas en tiempo real (sin Colyseus)

**Fecha**: 2026-12-21
**Estado**: Propuesto
**Decisores**: Diegogc-dev

> Nota: Socket.IO se instala en la fase 4 (multijugador online).

## Contexto

Las partidas 1 contra 1 requieren comunicación bidireccional con baja latencia: el cliente envía acciones y el servidor emite a cada jugador su vista y los eventos. Hay salas, reconexión y, sobre todo, **información oculta por jugador** (ADR-007), de modo que el servidor debe poder enviar mensajes distintos a cada participante.

## Opciones Consideradas

1. **WebSockets nativos (`ws`)** — mínimo y ligero, pero salas, reconexión y reintentos se implementan a mano.
2. **Socket.IO** — salas, ack, reconexión automática y fallback de transporte listos; control explícito de qué se emite a quién.
3. **Colyseus** — framework de salas de juego con sincronización automática de estado; la sincronización de estado por defecto choca con el control fino de la información oculta.
4. **Server-Sent Events + REST** — simple, pero unidireccional: las acciones irían por peticiones aparte.

## Decisión

Usar **Socket.IO** para las partidas online (salas, acciones, vistas por jugador, reconexión), junto a la API REST de Fastify.

## Justificación

- **Control explícito de la información oculta**: se emite a cada socket su propia vista; no hay estado compartido que se sincronice solo.
- **Salas y reconexión incluidas**, útiles para volver a una partida en curso.
- **Madurez y documentación** amplias, con buen soporte de TypeScript (eventos tipados con contratos de `packages/shared`).
- Encaja con un servidor autoritativo con partidas en memoria (ADR-007).

## Consecuencias

### Positivas

- Menos código de infraestructura de conexión.
- Contratos de eventos compartidos cliente ↔ servidor (con Zod, ADR-015).

### Negativas

- Más pesado que WebSockets nativos y con un protocolo propio (no es WebSocket "puro").
- Escalar a varias instancias requeriría un adaptador (p. ej. Redis), no necesario hoy.
- No aporta lógica de juego: matchmaking y ciclo de vida de salas se escriben a mano.

## Referencias

- CLAUDE.md, sección 2 (Tiempo real) y "Descartado: Colyseus"
- ADR-007 (servidor autoritativo), ADR-013 (Fastify), ADR-015 (Zod)
