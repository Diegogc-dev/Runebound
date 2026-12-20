# ADR-017: Usar Better Auth para la autenticación

**Fecha**: 2026-12-21
**Estado**: Propuesto
**Decisores**: Diegogc-dev

> Nota: se implementa en la fase 5 (auth, historial y CI).

## Contexto

Los usuarios necesitan cuenta para guardar mazos, jugar online y ver su historial. Hace falta registro e inicio de sesión con email y contraseña, y opcionalmente OAuth. La autenticación es sensible: es preferible no escribirla desde cero. Los datos de usuario viven en nuestra propia base de datos (ADR-016) y el servidor es nuestro (ADR-013).

## Opciones Consideradas

1. **Implementación propia (hash + sesiones/JWT a mano)** — control total, pero alto riesgo de errores de seguridad.
2. **Servicio externo (Auth0, Clerk, Firebase Auth)** — rápido de integrar, pero añade dependencia de terceros, posibles costes y datos de usuarios fuera de nuestra BD.
3. **Better Auth** — librería de autenticación para TypeScript que corre en nuestro servidor, con email/contraseña, OAuth y sesiones sobre nuestra BD.
4. **Lucia / Auth.js** — alternativas autoalojadas; Lucia está descontinuada como librería y Auth.js está muy orientado a Next.js.

## Decisión

Usar **Better Auth** con email + contraseña, y OAuth opcional.

## Justificación

- **Autoalojado**: los usuarios y sesiones viven en nuestro PostgreSQL, sin cuenta externa ni costes.
- **TypeScript-first** y agnóstico del framework (no exige Next.js).
- **Seguridad delegada**: hash de contraseñas, sesiones y flujos estándar ya resueltos.
- **Extensible**: OAuth se puede añadir sin rediseñar.

## Consecuencias

### Positivas

- Autenticación completa sin escribir criptografía propia.
- Datos de usuarios bajo nuestro control.

### Negativas

- Librería relativamente joven: menos historia y documentación que alternativas veteranas.
- Hay que verificar su integración concreta con Fastify, Prisma y la autenticación de sockets (ADR-014) antes de comprometerse; si falla, se escribirá un ADR que reemplace a este.
- Nosotros operamos la seguridad (recuperación de contraseña, correos, etc.).

## Referencias

- CLAUDE.md, sección 2 (Autenticación) y fase 5
- ADR-013 (Fastify), ADR-014 (Socket.IO), ADR-016 (PostgreSQL + Prisma)
