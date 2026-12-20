# ADR-023: Empaquetar la app de escritorio con Tauri (sin Electron)

**Fecha**: 2026-12-21
**Estado**: Propuesto
**Decisores**: Diegogc-dev

> Nota: es opcional y de la fase final; solo se decide si queda tiempo tras completar el juego web.

## Contexto

El juego se ejecuta en el navegador (ADR-008). Como extra se contempla ofrecerlo como app de Windows. Cualquier opción debe reutilizar la SPA ya construida sin reescribirla, y el resultado debe ser razonablemente ligero.

## Opciones Consideradas

1. **No ofrecer app de escritorio** — sin trabajo adicional; el navegador cubre el caso de uso.
2. **Electron** — muy maduro y con mucha documentación, pero incluye un Chromium y un Node completos por aplicación (instaladores pesados).
3. **Tauri** — usa el WebView del sistema con un núcleo en Rust, instaladores pequeños y menor consumo de memoria.
4. **PWA instalable** — opción más sencilla, pero con menos integración de escritorio.

## Decisión

Si se hace app de escritorio, usar **Tauri** para empaquetar la web de `apps/web`. Es opcional y no bloquea ninguna fase anterior.

## Justificación

- **Ligereza**: instaladores y consumo menores que con Electron.
- **Reutilización total**: la SPA no necesita cambios de arquitectura (otra razón para evitar SSR, ADR-008).
- **Seguridad por defecto**: el modelo de permisos de Tauri es más restrictivo.
- Coherente con el principio de añadir complejidad solo si aporta valor.

## Consecuencias

### Positivas

- App de Windows con poco esfuerzo sobre la web existente.
- Binarios pequeños.

### Negativas

- Requiere toolchain de Rust y conocer una pieza nueva.
- Depende del WebView del sistema (diferencias entre plataformas/versiones).
- Ecosistema más pequeño que el de Electron.
- Al ser Propuesto, puede acabar en Deprecado si se decide no hacerlo: se conservará el ADR igualmente.

## Referencias

- CLAUDE.md, sección 2 (Escritorio) y "Descartado: Electron"
- ADR-008 (React + Vite SPA), ADR-011 (tablero DOM)
