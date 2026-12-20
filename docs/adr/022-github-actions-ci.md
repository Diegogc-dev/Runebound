# ADR-022: Usar GitHub Actions como CI (lint + typecheck + tests en cada PR)

**Fecha**: 2026-12-21
**Estado**: Propuesto
**Decisores**: Diegogc-dev

> Nota: hoy solo existen los workflows de Claude (`claude.yml`, `claude-code-review.yml`). El workflow de CI con lint, typecheck y tests está previsto para la fase 5.

## Contexto

El repositorio está en GitHub y los cambios se integran mediante pull requests. El código lo escribe en buena parte una IA, por lo que una comprobación automática independiente de la máquina local es una red de seguridad importante. El motor de reglas, en particular, no debe romperse sin que nadie se entere.

## Opciones Consideradas

1. **Sin CI (solo comprobaciones locales)** — cero mantenimiento, pero depende de recordar ejecutar todo y no hay barrera en los PRs.
2. **GitHub Actions** — integrado en el repo, gratuito para el uso previsto, con estado visible en los PRs.
3. **GitLab CI / CircleCI / Jenkins** — potentes, pero obligan a salir del ecosistema de GitHub o a alojar infraestructura.
4. **Hooks de Git locales (Husky)** — rápidos, pero fáciles de saltar y no sustituyen una ejecución limpia.

## Decisión

Usar **GitHub Actions** para ejecutar `pnpm lint`, `pnpm typecheck` y `pnpm test` en cada PR, con Node y pnpm fijados según ADR-003. Los workflows de Claude ya presentes en `.github/workflows/` conviven con él.

## Justificación

- **Integración natural** con los PRs (estado visible, bloqueo de merges con fallos).
- **Un único lugar** para el repositorio, la CI y la revisión asistida por IA.
- **Coste cero y sin servidores propios** para este alcance.
- Aplica automáticamente las reglas de calidad (ADR-018, ADR-020).

## Consecuencias

### Positivas

- Detección temprana de regresiones, sobre todo en el motor.
- Disciplina de PRs incluso trabajando solo.

### Negativas

- Dependencia de GitHub y de sus límites de uso.
- Los E2E (ADR-019) requerirán servicios (BD, navegadores) y harán el workflow más lento y complejo.
- Hay que mantener los workflows al cambiar versiones de Node o pnpm.

## Referencias

- CLAUDE.md, secciones 2 y 4 (fase 5)
- `.github/workflows/`
- ADR-003, ADR-018, ADR-019, ADR-020
