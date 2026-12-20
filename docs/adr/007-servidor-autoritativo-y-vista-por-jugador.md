# ADR-007: Usar un servidor autoritativo que envía a cada jugador solo su vista

**Fecha**: 2026-12-21
**Estado**: Propuesto
**Decisores**: Diegogc-dev

> Nota: `apps/server` solo tiene un `index.ts` vacío; se implementa en las fases 3-4.

## Contexto

Runebound es 1 contra 1 en tiempo real. En un juego de cartas hay **información oculta** (mano y mazo del rival) y un jugador con malas intenciones podría manipular su cliente. Hay que decidir quién tiene el estado real de la partida y qué se envía a cada cliente.

## Opciones Consideradas

1. **Cliente autoritativo / peer-to-peer** — sin coste de servidor, pero cualquiera puede hacer trampas y ve el estado completo.
2. **Servidor retransmite el estado completo** — simple, pero filtra la mano y el mazo del rival al cliente.
3. **Servidor autoritativo + vista por jugador** — el servidor valida con el motor y envía `getPlayerView(state, playerId)` y eventos.
4. **Servidor autoritativo con base de datos como fuente de verdad** (estado en BD en cada acción) — más durable, pero lento y complejo para el alcance.

## Decisión

El estado real de la partida vive **en memoria en el servidor** (un `Map` de salas). El cliente envía **intenciones (acciones)**; el servidor las valida con el motor (ADR-005), las aplica y emite a cada jugador **su vista** y los eventos. Nunca se envía el estado completo. Al terminar se persisten resultado y log de acciones (ADR-016).

## Justificación

- **Anti-trampas**: el cliente no puede aplicar acciones ilegales, el servidor rechaza lo que no sea legal.
- **Información oculta**: la vista por jugador es la única forma de proteger la mano y el mazo.
- **Simplicidad**: en memoria no hace falta Redis ni persistir cada acción (Redis solo si se escala a varias instancias).
- **Reconexión**: al volver, el jugador recibe su vista actual.

## Consecuencias

### Positivas

- Seguridad e integridad de la partida por diseño.
- El cliente es una proyección del estado (usa `getLegalActions` solo para resaltar).

### Negativas

- Si el servidor se reinicia, se pierden las partidas en curso (el log de acciones persistido solo ayuda al terminar).
- Latencia: cada acción hace ida y vuelta al servidor.
- No escala a varias instancias sin añadir un almacén compartido (Redis) y un ADR nuevo.

## Referencias

- CLAUDE.md, sección 3 (Servidor) y "Descartado": Redis
- ADR-005 (motor puro), ADR-014 (Socket.IO), ADR-016 (PostgreSQL)
