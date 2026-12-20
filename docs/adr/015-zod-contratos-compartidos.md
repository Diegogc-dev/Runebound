# ADR-015: Usar Zod para validar y compartir contratos entre cliente y servidor

**Fecha**: 2026-12-20
**Estado**: Aceptado
**Decisores**: Diegogc-dev

## Contexto

TypeScript solo comprueba tipos en compilación. Todo lo que cruza una frontera (peticiones REST, eventos Socket.IO, variables de entorno, JSON de la BD) llega como datos no confiables en tiempo de ejecución. En un juego donde el servidor es autoritativo (ADR-007), validar lo que envía el cliente es una cuestión de seguridad. Además, cliente y servidor deben acordar el formato de los mensajes.

## Opciones Consideradas

1. **Solo tipos TypeScript** — cero coste, pero sin validación real en runtime.
2. **Validación manual con `if`** — sin dependencia, pero repetitiva y propensa a errores.
3. **Zod** — esquemas en TypeScript que validan en runtime y generan el tipo estático (`z.infer`).
4. **JSON Schema + Ajv / io-ts / Valibot** — alternativas válidas; Zod destaca por la ergonomía y el ecosistema.

## Decisión

Usar **Zod** (v4) para definir los esquemas de los contratos en `packages/shared`, compartidos por `web` y `server`. Los payloads de entrada se validan con Zod; se prefiere `unknown` + Zod a `any`.

## Justificación

- **Una sola definición**: el esquema da validación en runtime y el tipo para el compilador, sin desincronizarse.
- **Seguridad**: el servidor rechaza mensajes mal formados antes de llegar al motor.
- **Integración**: funciona con Fastify (ADR-013), Socket.IO (ADR-014) y los formularios del cliente.
- **Ecosistema** amplio y documentación abundante.

## Consecuencias

### Positivas

- Contratos explícitos y versionables entre cliente y servidor.
- Errores de validación claros.

### Negativas

- Coste de ejecución de validar cada mensaje (asumible en un juego por turnos).
- `shared` depende de Zod, y el bundle del cliente lo incluye.
- Hay que mantener esquemas cuando cambia el motor (`shared` puede depender de `engine` para tipos, nunca al revés).

## Referencias

- CLAUDE.md, secciones 2, 3 y 6
- `packages/shared/package.json`
- ADR-001 (TypeScript strict), ADR-007 (servidor autoritativo)
