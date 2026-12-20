# ADR-016: Usar PostgreSQL como base de datos y Prisma como ORM

**Fecha**: 2026-12-21
**Estado**: Propuesto
**Decisores**: Diegogc-dev

> Nota: el contenedor de PostgreSQL 17 ya está en `docker-compose.yml`; `apps/server/prisma/` está vacío y Prisma se instala en la fase 3.

## Contexto

Hay que persistir usuarios, mazos (con sus cartas y cantidades), el catálogo (o su seed), y el historial de partidas con su log de acciones (`Match`, `MatchAction`) para replays. Los datos son claramente relacionales (usuario → mazos → cartas; partida → acciones) y se requiere integridad (cantidades, claves foráneas). Las partidas activas NO se guardan en BD (ADR-007).

## Opciones Consideradas

Base de datos:

1. **PostgreSQL** — relacional, robusto, soporta JSON para acciones, estándar.
2. **MongoDB** — flexible con documentos, pero los datos aquí son relacionales y la integridad se llevaría a mano.
3. **SQLite** — cero infraestructura, pero limitada para un servidor multiusuario y menos representativa de un despliegue real.

ORM:

1. **Prisma** — esquema declarativo, migraciones (`prisma migrate`), cliente tipado.
2. **Drizzle** — ligero y cercano al SQL, pero menos asentado en tooling de migraciones y menos curva de aprendizaje guiada.
3. **SQL a mano / query builder (Kysely)** — control total, más código y sin migraciones integradas.

## Decisión

Usar **PostgreSQL** (17, vía Docker Compose) con **Prisma** como ORM y migraciones con `prisma migrate`.

## Justificación

- **Datos relacionales**: mazos, cartas y partidas se modelan bien con tablas y claves foráneas.
- **JSON donde conviene**: la acción de cada `MatchAction` se guarda como JSON.
- **Tipado de extremo a extremo**: Prisma genera tipos coherentes con el modelo, en línea con ADR-001.
- **Migraciones versionadas** con el esquema como fuente de verdad.
- **Entorno local simple**: un contenedor (ADR-021).

## Consecuencias

### Positivas

- Integridad referencial y consultas de historial sencillas.
- Esquema legible y migraciones reproducibles.

### Negativas

- Requiere Docker/Postgres en local.
- Prisma añade un paso de generación de cliente y una capa de abstracción.
- Cambios de esquema implican migraciones y cuidado con los datos existentes.

## Referencias

- CLAUDE.md, secciones 2 y 3 (Modelo de datos)
- `docker-compose.yml`
- ADR-007, ADR-021
