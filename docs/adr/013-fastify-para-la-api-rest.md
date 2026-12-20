# ADR-013: Usar Fastify para la API REST (sin NestJS)

**Fecha**: 2026-12-21
**Estado**: Propuesto
**Decisores**: Diegogc-dev

> Nota: `apps/server` aún no tiene dependencias instaladas; Fastify se incorpora en la fase 3.

## Contexto

El servidor expone REST para autenticación, catálogo, CRUD de mazos, perfil e historial, y convive con Socket.IO para las partidas (ADR-014). Todos los payloads de entrada deben validarse con Zod (ADR-015). El proyecto lo desarrolla una sola persona, así que importa que el framework sea ligero y fácil de entender.

## Opciones Consideradas

1. **Express** — el más conocido, pero sin tipado nativo ni validación integrada, y con menos desarrollo activo.
2. **Fastify** — rápido, buen soporte de TypeScript, ciclo de vida y plugins claros, y validación por esquemas.
3. **NestJS** — estructura opinada con módulos e inyección de dependencias; mucha ceremonia para el tamaño del proyecto.
4. **Hono** — ligero y moderno, pero con menos integración con el ecosistema que se usará (Socket.IO, Better Auth).

## Decisión

Usar **Fastify** para la API REST en `apps/server`. Sin NestJS.

## Justificación

- **Proporcional al proyecto**: suficiente estructura (plugins, hooks, esquemas) sin la ceremonia de NestJS.
- **TypeScript y validación**: encaja con el uso de Zod en las fronteras.
- **Coexistencia con Socket.IO**: se puede compartir el servidor HTTP subyacente.
- **Aprendizaje**: pocos conceptos y muy explícitos, mejor para entender qué hace cada pieza.

## Consecuencias

### Positivas

- Servidor pequeño y fácil de leer.
- Buen rendimiento sin esfuerzo.

### Negativas

- La arquitectura (capas, módulos, errores) la define el proyecto; no viene impuesta.
- Más piezas a elegir a mano (adaptadores, plugins) que en un framework "con baterías".
- Necesitará documentación propia de convenciones del servidor.

## Referencias

- CLAUDE.md, sección 2 (Backend HTTP) y "Descartado: NestJS"
- ADR-014 (Socket.IO), ADR-015 (Zod), ADR-017 (Better Auth)
