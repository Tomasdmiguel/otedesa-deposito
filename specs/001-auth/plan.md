# Implementation Plan: Autenticación del encargado

**Branch**: `auth` | **Date**: 2026-12-17 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/001-auth/spec.md`

## Summary

El encargado inicia sesión con email y contraseña, cierra sesión y recupera la contraseña con
un código de 6 dígitos que le llega por email. La API guarda sesiones opacas en Postgres que
vencen tras 30 días sin uso, hashea contraseñas con `scrypt` y envía el código con la API HTTP
de Brevo, porque Render gratis bloquea SMTP. Los límites de intentos viven en la base.

Como es la primera feature, el plan también arma las bases del monorepo: workspaces `app`,
`api` y `contracts`, migraciones, tests contra Postgres y el cliente HTTP con "Conectando...".
Detalle de cada decisión en [research.md](research.md).

## Technical Context

**Language/Version**: TypeScript en modo estricto; Node 24 LTS en la API.

**Primary Dependencies**:

| Paquete | Dónde | Por qué (Límites: toda dependencia se justifica) |
|---|---|---|
| `express` | api | Stack fijado por la constitución. |
| `zod` | contracts | Validación obligatoria (principios VIII y XII). |
| `pg` | api | Cliente de Postgres; SQL directo para controlar restricciones y transacciones. |
| `node-pg-migrate` | api | Migraciones versionadas (principio IX). |
| `expo`, `expo-router` | app | Stack fijado; navegación con rutas protegidas. |
| `expo-secure-store` | app | Exigido por el principio IX para el token. |
| `@tanstack/react-query` | app | Exigido por el principio IX para datos de la API. |
| `nativewind`, `tailwindcss` | app | Stack fijado por la constitución. |
| `react`, `react-native`, `react-native-screens`, `react-native-safe-area-context`, `expo-linking`, `expo-constants`, `expo-status-bar` | app | Las exigen Expo y Expo Router. Se instalan con `npx expo install` para que coincidan con la versión de Expo. |
| `react-native-reanimated` | app | La exige NativeWind. |
| `babel-preset-expo`, `@types/react` | dev (app) | Build y tipos de la app. |
| `vitest`, `supertest`, `tsx`, `typescript`, `@types/*` | dev | Tests de la API (principio VI), ejecución en desarrollo y tipos. |

Sin dependencias para hashing, tokens, email ni variables de entorno: se usan `node:crypto`,
`fetch` y `--env-file` de Node.

**Storage**: PostgreSQL en Neon. Tablas `encargado`, `sesion`, `codigo_recuperacion` y
`pedido_recuperacion` ([data-model.md](data-model.md)).

**Testing**: Vitest + Supertest contra Postgres real (rama `test` de Neon en local, servicio de
Postgres en GitHub Actions). Reloj y envío de email inyectados.

**Target Platform**: API en Render (plan gratis, Linux). App como APK para Android.

**Project Type**: app móvil + API, en un monorepo con npm workspaces.

**Performance Goals**: un solo usuario. Con la API despierta, el login responde en menos de
2 segundos para cumplir SC-001 (menos de 30 segundos en total).

**Constraints**:

- Render gratis duerme la API y tarda unos 50 segundos en despertar: el cliente espera hasta
  70 segundos y muestra "Conectando...".
- Render gratis bloquea SMTP: el email sale por HTTPS.
- Brevo gratis: 300 emails por día; sin dominio propio el email puede llegar a spam.

**Scale/Scope**: 1 usuario, 4 tablas, 5 rutas, 4 pantallas (login, pedir código, escribir
código, inicio provisorio con "Cerrar sesión").

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principio | Cómo lo cumple el plan | Estado |
|---|---|---|
| I. TypeScript estricto | `strict: true` en los 3 workspaces; `npm run typecheck` en CI; sin `any`. | Cumple |
| II. La API valida | Bloqueos, vencimientos, límites y reglas de contraseña se validan en la API. La app solo repite campos vacíos y coincidencia de contraseñas. | Cumple |
| III. Tamaños | Componentes compartidos de botón y campo con mínimo 48 dp y texto de 16 pt. Se revisa en la validación manual. | Cumple |
| IV. Errores sin términos técnicos | `mensaje` en español en cada error del contrato. | Cumple |
| V. Confirmar lo que no se deshace | Ninguna acción de esta feature es irreversible: cerrar sesión se deshace entrando de nuevo. | No aplica |
| VI. Terminado es cumplir la spec | Tabla de tests por criterio en [quickstart.md](quickstart.md); interfaz revisada contra la spec. | Cumple |
| VII. Arquitectura por feature | `api/src/features/auth/` y `app/src/features/auth/`. Lo que hoy usa solo `auth` (reloj, verificación de sesión, envío de email, cliente HTTP, token y componentes de UI) vive en `auth` y pasa a `shared/` cuando lo use una segunda feature. La infraestructura que usan `app.ts` y `server.ts` (`db.ts`, `http/errores.ts`, `http/validar.ts`) no es código de una feature y queda en `api/src/shared/`. | Cumple |
| VIII. Calidad de datos | Zod en cada ruta; transacciones en login, pedido y confirmación; `CHECK` y únicos en la base. Esta feature no mueve stock ni guarda precios. | Cumple |
| IX. Convenciones | TanStack Query para la sesión, hooks por feature, token en `expo-secure-store`, capas ruta → servicio → datos, migraciones versionadas. Se entrega en un PR con la spec. | Cumple |
| X. Secretos | `.env.example` en `app/` y `api/`; secretos solo en Render y GitHub; `EXPO_PUBLIC_API_URL` no es secreta; tests y seeds con datos ficticios. | Cumple |
| XI. Autenticación | `scrypt`; token con vencimiento de 30 días sin uso; código que vence, sirve una vez y se guarda como HMAC; test de 401 sin token. | Cumple |
| XII. Contratos | Esquemas en `contracts/src/auth.ts`, tipos con `z.infer`. No hay valores `numeric` en esta feature. | Cumple |
| XIII. Fechas | Todas las columnas de fecha son `timestamptz`, asignadas por la API. La app no muestra fechas en esta feature. | Cumple |
| Límites | Todo con plan gratis (Render, Neon, Brevo); dependencias justificadas arriba; "Conectando..." en cada espera. | Cumple |

**Resultado**: pasa antes de la investigación y después del diseño. No hay violaciones que
justificar.

## Project Structure

### Documentation (this feature)

```text
specs/001-auth/
├── plan.md              # Este archivo
├── research.md          # Decisiones técnicas
├── data-model.md        # Tablas, reglas y estados
├── quickstart.md        # Cómo validar la feature
├── contracts/
│   └── auth-api.md      # Rutas, requests, responses y errores
└── tasks.md             # Lo crea /speckit-tasks
```

### Source Code (repository root)

```text
package.json                      # npm workspaces: app, api, contracts; scripts typecheck y test
.github/workflows/ci.yml          # typecheck + tests de la API con Postgres como servicio

contracts/
├── package.json                  # @otedesa/contracts, solo depende de zod
└── src/
    ├── errores.ts                # esquema del error común
    ├── auth.ts                   # esquemas de login, recuperación, sesión
    └── index.ts

api/
├── .env.example
├── migrations/
│   └── 0001_auth.sql             # encargado, sesion, codigo_recuperacion, pedido_recuperacion
├── scripts/
│   └── crear-encargado.ts        # crea el único encargado con contraseña hasheada
├── src/
│   ├── server.ts                 # arranca la app
│   ├── app.ts                    # crea la app Express con dependencias inyectadas
│   ├── config.ts                 # variables de entorno validadas con Zod
│   ├── features/
│   │   └── auth/
│   │       ├── auth.routes.ts
│   │       ├── auth.service.ts   # reglas: bloqueo, códigos, sesiones
│   │       ├── auth.repository.ts
│   │       ├── crypto.ts         # scrypt, tokens y HMAC del código
│   │       ├── reloj.ts          # interfaz de reloj (real y falso en tests)
│   │       ├── requerir-sesion.ts  # verifica y renueva la sesión
│   │       └── email/            # interfaz de envío, Brevo y falso para tests
│   └── shared/
│       ├── db.ts                 # pool y helper de transacciones
│       └── http/
│           ├── errores.ts        # errores con código y mensaje; nunca stack traces
│           └── validar.ts        # middleware de Zod
└── tests/
    └── auth/                     # un archivo por historia de usuario

app/
├── .env.example
└── src/
    ├── app/                      # rutas de Expo Router, solo delegan en features
    │   ├── _layout.tsx           # QueryClient y estilos
    │   ├── (publico)/
    │   │   ├── login.tsx
    │   │   ├── recuperar.tsx
    │   │   └── recuperar-codigo.tsx
    │   └── (privado)/
    │       ├── _layout.tsx       # redirige al login si no hay sesión
    │       └── index.tsx         # inicio provisorio con "Cerrar sesión"
    ├── features/
    │   └── auth/
    │       ├── pantallas/        # Login, PedirCodigo, EscribirCodigo
    │       ├── hooks/            # useSesion, useLogin, useLogout, usePedirCodigo, useConfirmarCodigo
    │       ├── api/
    │       │   ├── cliente.ts    # token, espera de 70 s, manejo de 401 y sin conexión
    │       │   └── token.ts      # lectura y escritura en expo-secure-store
    │       └── ui/               # Boton, Campo, CampoContrasena, MensajeError (48 dp, 16 pt)
    └── shared/                   # vacío hasta que una segunda feature reuse algo de auth
```

**Structure Decision**: monorepo con `app/`, `api/` y `contracts/` como manda la constitución,
y código por feature dentro de cada uno. La pantalla de inicio es provisoria: la reemplaza la
primera feature de stock.

## Complexity Tracking

No hay violaciones de la constitución que justificar.
