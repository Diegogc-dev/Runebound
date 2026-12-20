# ADR-021: Entorno local con Docker Compose (solo PostgreSQL) y despliegue local-first

**Fecha**: 2026-12-20
**Estado**: Aceptado
**Decisores**: Diegogc-dev

## Contexto

El proyecto es un TFM individual: no se publica en producción. El código de aplicación (web y server) se ejecuta con Node directamente. Lo único que cuesta instalar y mantener en cada máquina es PostgreSQL. Puntualmente se quiere jugar entre dos PCs, lo que exigiría alojar el servidor en algún sitio con proceso persistente (WebSockets).

## Opciones Consideradas

1. **PostgreSQL instalado directamente en el sistema** — sin Docker, pero versiones y datos difíciles de reproducir entre máquinas.
2. **Docker Compose solo para PostgreSQL** — la BD en un contenedor reproducible; la app corre en el host.
3. **Docker Compose para todo (web + server + BD)** — entorno idéntico, pero ciclo de desarrollo más lento y más configuración.
4. **Plataforma gestionada desde el inicio (Railway / Render / Fly.io)** — comodidad y acceso externo, pero coste y complejidad prematuros.
5. **Kubernetes / microservicios / Redis** — innecesarios a este tamaño.

## Decisión

Usar **Docker Compose únicamente para PostgreSQL 17** (`docker-compose.yml`, volumen `pgdata`). Web y server se ejecutan en el host. **Todo en local por defecto**; si se quiere jugar entre dos PCs, se desplegará en Railway, Render o Fly.io (el backend necesita proceso persistente, no serverless).

## Justificación

- **Reproducibilidad con mínimo esfuerzo**: `docker compose up -d` y la BD está lista.
- **Desarrollo ágil**: HMR de Vite y recarga del servidor sin contenedores intermedios.
- **Alcance realista**: no se publica; evitar infraestructura que no aporta al objetivo.
- **Camino abierto**: el despliegue en un PaaS se puede añadir más tarde con un ADR propio.

## Consecuencias

### Positivas

- Puesta en marcha sencilla y coste cero.
- Misma versión de BD en todas las máquinas.

### Negativas

- Hace falta Docker instalado.
- Las credenciales del compose (`runebound/runebound`) son solo de desarrollo: nunca deben usarse fuera de local.
- Jugar entre dos PCs requiere trabajo adicional (despliegue o túnel) aún no resuelto.

## Referencias

- CLAUDE.md, sección 2 (Entorno local, Despliegue) y "Descartado: Redis, Kubernetes"
- `docker-compose.yml`
- ADR-007, ADR-016
