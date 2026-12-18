---

description: "Tareas para implementar la autenticación del encargado"
---

# Tareas: Autenticación del encargado

**Input**: documentos de diseño en `/specs/001-auth/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md),
[data-model.md](data-model.md), [contracts/auth-api.md](contracts/auth-api.md),
[quickstart.md](quickstart.md)

**Tests**: obligatorios. El principio VI de la constitución exige un test de la API por cada
criterio de negocio, y el principio XI un test de 401 sin token. Los criterios de interfaz se
verifican con la checklist manual `checklists/interfaz.md`, que marca el usuario en el celular.

**Organización**: las tareas se agrupan por historia de usuario para implementar y probar cada
una por separado.

## Formato: `[ID] [P?] [Story] Descripción`

- **[P]**: se puede hacer en paralelo (otro archivo, sin depender de tareas pendientes).
- **[Story]**: historia de la spec a la que pertenece (US1, US2, US3).
- Cada tarea dice el archivo exacto.

## Convenciones de rutas

Monorepo con npm workspaces (ver la estructura de [plan.md](plan.md)):

- API: `api/src/`, `api/tests/`, `api/migrations/`, `api/scripts/`
- App: `app/src/`
- Contratos: `contracts/src/`

## Reglas para todas las tareas

- TypeScript estricto, sin `any` (principio I).
- Una feature no importa de otra; `shared/` solo para lo que usan dos o más features (principio VII). Lo que hoy usa solo `auth` (reloj, verificación de sesión, email, cliente HTTP, token, componentes de UI) vive en `auth` y se mueve a `shared/` cuando lo use una segunda feature.
- Los mensajes de error usan los textos exactos de la sección "Mensajes" de [contracts/auth-api.md](contracts/auth-api.md).
- La API valida con Zod antes del servicio; capas ruta → servicio → datos (principios VIII y IX).
- Los tipos se infieren con `z.infer` de `@otedesa/contracts`; nada de tipos a mano que dupliquen un esquema (principio XII).
- Las respuestas de error usan el formato común del contrato y nunca incluyen stack traces ni SQL.
- Las interfaces usan solo los tokens de `docs/diseno.md`: nada de colores ni tamaños sueltos.
- Tests, seeds y ejemplos usan datos ficticios (`encargado@ejemplo.com`), nunca datos reales (principio X).
- Nunca se loguean ni se devuelven contraseñas, tokens ni códigos (FR-018).

---

## Phase 1: Setup (infraestructura compartida)

**Purpose**: armar el monorepo y los tres workspaces. Instala las dependencias listadas en la
tabla "Primary Dependencies" de [plan.md](plan.md), y ninguna otra. Si alguna herramienta
pide una dependencia que no está en esa tabla, frenar y avisar al usuario.

- [ ] T001 Crear el `package.json` raíz con npm workspaces `["app", "api", "contracts"]`, `"engines": { "node": ">=24" }`, y los scripts `typecheck` (corre `typecheck` en los 3 workspaces) y `test` (corre `test -w api`); crear `tsconfig.base.json` con `"strict": true`, `"noUncheckedIndexedAccess": true` y `"noImplicitAny": true`; agregar `.env` y `node_modules/` a `.gitignore` en la raíz
- [ ] T002 [P] Crear el workspace `contracts/`: `contracts/package.json` como `@otedesa/contracts` con `zod` como única dependencia, `contracts/tsconfig.json` que extiende `tsconfig.base.json` (con `composite: true` para las referencias de proyecto de la API), script `typecheck`, y `contracts/src/index.ts` vacío que reexportará los esquemas
- [ ] T003 [P] Crear el workspace `api/`: `api/package.json` con `express`, `pg`, `node-pg-migrate`, `@otedesa/contracts` y, en dev, `vitest`, `supertest`, `tsx`, `typescript`, `@types/express`, `@types/pg`, `@types/supertest`, `@types/node`; scripts `dev` (`tsx watch --env-file=.env src/server.ts`), `migrate` (node-pg-migrate con `migrations/` y `DATABASE_URL`), `crear-encargado` (`tsx --env-file=.env scripts/crear-encargado.ts`), `migrate:test` (`node-pg-migrate up -d DATABASE_URL_TEST`, con `.env` cargado), `test` (`vitest run`), `typecheck` (`tsc --noEmit`); `api/tsconfig.json` que extiende la base y referencia `../contracts`; `api/vitest.config.ts` con los tests en serie (`fileParallelism: false`) porque comparten la base, y que carga `api/.env` con `process.loadEnvFile()` de Node solo si el archivo existe (en CI no existe y las variables vienen del workflow), sin agregar dependencias
- [ ] T004 [P] Crear el workspace `app/` con Expo y TypeScript: `app/package.json` con `expo`, `expo-router`, `expo-secure-store`, `@tanstack/react-query`, `nativewind`, `tailwindcss`, `@otedesa/contracts` y las que exigen Expo, Expo Router y NativeWind según la tabla del plan (`react`, `react-native`, `react-native-screens`, `react-native-safe-area-context`, `expo-linking`, `expo-constants`, `expo-status-bar`, `react-native-reanimated`; en dev `babel-preset-expo` y `@types/react`), instaladas con `npx expo install` para que coincidan con la versión de Expo; `app/app.json` con `"main": "expo-router/entry"` y la carpeta de rutas en `src/app`; `app/tsconfig.json` que extiende la base; `app/metro.config.js` configurado para el monorepo (que tome `contracts` como fuente) y para NativeWind; `app/tailwind.config.js`, `app/global.css` y `app/babel.config.js` para NativeWind; script `typecheck` (`tsc --noEmit`)
- [ ] T005 [P] Crear `api/.env.example` con las claves `DATABASE_URL`, `DATABASE_URL_TEST`, `BREVO_API_KEY`, `EMAIL_FROM`, `RECOVERY_CODE_SECRET`, `PORT`, todas sin valor; y `app/.env.example` con `EXPO_PUBLIC_API_URL` sin valor (principio X)
- [ ] T006 [P] Crear `.github/workflows/ci.yml`: en cada push y PR, Node 24, `npm ci`, `npm run typecheck`, levantar Postgres como servicio, correr las migraciones contra `DATABASE_URL_TEST` y `npm run test`; las claves secretas se leen de los Secrets de GitHub Actions, nunca escritas en el archivo

---

## Phase 2: Foundational (prerrequisitos que bloquean todo)

**Purpose**: base de datos, servidor, manejo de errores, cliente HTTP y componentes de UI que
usan todas las historias.

**⚠️ CRITICAL**: ninguna historia puede empezar hasta terminar esta fase.

### Base de datos y servidor

- [ ] T007 Crear la migración `api/migrations/0001_auth.sql` con las 4 tablas de [data-model.md](data-model.md), literal:
  - `encargado`: `id uuid` PK; `email text` obligatorio, único, `CHECK (email = lower(btrim(email)))`; `hash_contrasena text` obligatorio; `intentos_fallidos integer` obligatorio, por defecto 0, `CHECK (intentos_fallidos >= 0)`; `bloqueado_hasta timestamptz` opcional; `creado_en timestamptz` obligatorio, por defecto `now()`; y `CREATE UNIQUE INDEX encargado_unico ON encargado ((true))`
  - `sesion`: `id uuid` PK; `encargado_id uuid` obligatorio, referencia a `encargado(id)` `ON DELETE CASCADE`; `hash_token text` obligatorio y único; `creada_en timestamptz` obligatorio, por defecto `now()`; `ultimo_uso timestamptz` obligatorio, por defecto `now()`, `CHECK (ultimo_uso >= creada_en)`
  - `codigo_recuperacion`: `id uuid` PK; `encargado_id uuid` obligatorio, referencia a `encargado(id)` `ON DELETE CASCADE`; `hash_codigo text` obligatorio; `creado_en timestamptz` obligatorio, por defecto `now()`; `vence_en timestamptz` obligatorio, `CHECK (vence_en > creado_en)`; `intentos_fallidos integer` obligatorio, por defecto 0, `CHECK (intentos_fallidos BETWEEN 0 AND 5)`; `estado text` obligatorio, `CHECK (estado IN ('vigente', 'usado', 'reemplazado', 'anulado'))`; y `CREATE UNIQUE INDEX codigo_vigente_unico ON codigo_recuperacion (encargado_id) WHERE estado = 'vigente'`
  - `pedido_recuperacion`: `id bigint` PK generada; `email text` obligatorio, `CHECK (email = lower(btrim(email)))`; `pedido_en timestamptz` obligatorio, por defecto `now()`; índice sobre `(email, pedido_en)`
- [ ] T008 [P] Crear `api/src/config.ts`: valida con Zod `DATABASE_URL`, `BREVO_API_KEY`, `EMAIL_FROM` (email), `RECOVERY_CODE_SECRET` (mínimo 32 caracteres) y `PORT` (número, por defecto 3000); si falta o está mal alguna, la API no arranca y el mensaje nombra la variable sin mostrar su valor
- [ ] T009 [P] Crear `api/src/shared/db.ts`: crea un `Pool` de `pg` a partir de una URL y exporta `enTransaccion(pool, fn)`, que hace `BEGIN`, ejecuta `fn(client)`, hace `COMMIT` y ante cualquier error `ROLLBACK` y vuelve a lanzarlo
- [ ] T010 [P] Crear `api/src/features/auth/reloj.ts`: interfaz `Reloj { ahora(): Date }`, `relojReal` y `crearRelojFalso(inicio)` con `avanzar(ms)`, para que los tests controlen los vencimientos de 15 minutos y 30 días
- [ ] T011 [P] Crear `contracts/src/errores.ts`: esquema Zod del error común `{ error: { codigo, mensaje, reintentarEnSegundos?, campos? } }` con `codigo` como enum de `DATOS_INVALIDOS`, `SESION_INVALIDA`, `CREDENCIALES_INVALIDAS`, `LOGIN_BLOQUEADO`, `DEMASIADOS_PEDIDOS`, `CODIGO_VENCIDO`, `CODIGO_INVALIDO`; `reintentarEnSegundos` entero; `campos` objeto de campo → mensaje; exportar el tipo con `z.infer` y reexportar desde `contracts/src/index.ts`
- [ ] T012 Crear `api/src/shared/http/errores.ts`: clase `ErrorDeApi` con `codigo`, HTTP, `mensaje` y extras opcionales, una función por cada código de la tabla de [contracts/auth-api.md](contracts/auth-api.md) con su HTTP (400, 401, 429) y su mensaje en español sin términos técnicos que dice qué hacer (FR-019), y el middleware final de Express que convierte `ErrorDeApi` al formato común y cualquier otro error en un 500 con "Algo salió mal. Intentá de nuevo en unos minutos.", sin stack trace ni SQL. Los textos son los de la sección "Mensajes" del contrato; `LOGIN_BLOQUEADO` y `DEMASIADOS_PEDIDOS` reciben los segundos y escriben `{n}` en minutos redondeados hacia arriba, con "1 minuto" en singular (depende de T011)
- [ ] T013 [P] Crear `api/src/shared/http/validar.ts`: middleware `validar(esquema)` que valida `req.body` con Zod y, si falla, responde `400 DATOS_INVALIDOS` con el mensaje general del contrato y `campos` (un mensaje por campo, con los textos de la tabla de `campos` del contrato); si pasa, reemplaza `req.body` por el valor parseado
- [ ] T014 [P] Crear `api/src/features/auth/crypto.ts` con `node:crypto` y sin dependencias:
  - `hashearContrasena(texto)`: `scrypt` con sal aleatoria de 16 bytes, devuelve el formato `scrypt$N$r$p$sal$hash`
  - `verificarContrasena(texto, hash)`: recalcula con los parámetros guardados y compara con `timingSafeEqual`
  - `generarToken()`: 32 bytes de `randomBytes` en base64url; `hashearToken(token)`: SHA-256 en hexadecimal
  - `generarCodigo()`: 6 dígitos con `randomInt`, con ceros a la izquierda; `hashearCodigo(codigo, secreto)`: HMAC-SHA256 en hexadecimal; comparación con `timingSafeEqual`
- [ ] T015 Crear `api/src/app.ts` con `crearApp({ pool, reloj, email, secretoCodigo })`, que arma Express con `express.json()`, monta las rutas de features y termina con el middleware de errores de T012; y `api/src/server.ts`, que lee `config.ts`, crea el pool, usa `relojReal` de `api/src/features/auth/reloj.ts` y el envío real de email, y escucha en `PORT` (depende de T008, T009, T010, T012). Mientras no exista el envío por Brevo (T040), `server.ts` usa un envío que solo registra que se pidió un email, sin el código
- [ ] T016 Crear `api/scripts/crear-encargado.ts`: pide email y contraseña por consola (la contraseña sin mostrarla), normaliza el email con minúsculas y sin espacios en los bordes, exige contraseña de al menos 8 caracteres, la hashea con `hashearContrasena` e inserta la única fila de `encargado`; si ya existe un encargado, avisa y no hace nada (depende de T007, T014)
- [ ] T017 Crear `api/tests/helpers.ts`: arma la app con `crearApp` usando `DATABASE_URL_TEST`, un reloj falso y un envío de email falso que guarda los mensajes; `limpiarBase()` vacía las 4 tablas antes de cada test; `crearEncargadoDePrueba({ email: 'encargado@ejemplo.com', contrasena })` (depende de T015)

### App: base compartida

- [ ] T018 Crear `docs/diseno.md` con el subagente `disenador`: tokens de color, tipografía (texto ≥ 16 pt), espaciado y tamaño mínimo tocable (48 dp) para NativeWind, y cómo se ven botón, campo, campo de contraseña y mensaje de error. Esperar a que el usuario lo apruebe antes de T020
- [ ] T019 [P] Crear `app/src/features/auth/api/token.ts`: `leerToken()`, `guardarToken(token)` y `borrarToken()` con `expo-secure-store`, nunca AsyncStorage (principio IX)
- [ ] T020 Crear los componentes en `app/src/features/auth/ui/` usando solo los tokens de `docs/diseno.md`: `Boton.tsx` (mínimo 48 dp, texto ≥ 16 pt; con `cargando` muestra "Conectando..." y queda deshabilitado, FR-020), `Campo.tsx` (etiqueta, error del campo debajo, mínimo 48 dp), `CampoContrasena.tsx` (oculta lo escrito y un botón de 48 dp lo muestra u oculta con un toque, FR-021) y `MensajeError.tsx` (depende de T018)
- [ ] T021 Crear `app/src/features/auth/api/cliente.ts`: `pedir(ruta, { metodo, cuerpo, esquemaRespuesta })` que usa `EXPO_PUBLIC_API_URL`, agrega `Authorization: Bearer` si hay token, espera hasta 70 segundos, valida la respuesta con el esquema de `@otedesa/contracts`, y lanza un error tipado con el `codigo` y el `mensaje` del contrato; si no hay conexión, el mensaje es "No hay conexión. Revisá internet e intentá de nuevo."; ante `401 SESION_INVALIDA` en una ruta privada, borra el token y avisa para que la app vaya al login con "Tu sesión venció. Volvé a entrar." (depende de T011, T019)
- [ ] T022 Crear `app/src/app/_layout.tsx`: importa `global.css`, crea el `QueryClient` y envuelve las rutas con `QueryClientProvider`; sin estado global para datos de la API (principio IX)

**Checkpoint**: la API arranca, las migraciones corren, los tests pueden conectarse a la base de
test y la app abre con sus componentes base.

---

## Phase 3: User Story 1 - Iniciar sesión (Priority: P1) 🎯 MVP

**Goal**: el encargado entra con email y contraseña, y al reabrir la app entra directo mientras
la sesión esté vigente (30 días sin uso).

**Independent Test**: con el encargado creado con `crear-encargado`, entrar con datos
correctos lleva a inicio; con datos incorrectos se queda en el login con el mensaje de la spec.

### Tests de la API para User Story 1

> Escribirlos primero y verificar que fallan antes de implementar.

- [ ] T023 [P] [US1] Crear `api/tests/auth/login.test.ts`:
  - login correcto devuelve `200` con `token` y `email` (US1-1, FR-001)
  - contraseña incorrecta y email no registrado devuelven el mismo `401 CREDENCIALES_INVALIDAS` con el mismo `mensaje` "Email o contraseña incorrectos. Revisalos e intentá de nuevo." (US1-2, US1-3, FR-002)
  - email vacío devuelve `400 DATOS_INVALIDOS` con `campos.email` "Escribí tu email." y contraseña vacía con `campos.contrasena` "Escribí tu contraseña." (US1-4)
  - `"  Encargado@Ejemplo.COM "` entra igual; la contraseña con otra mayúscula no entra (caso borde de email)
  - 5 intentos fallidos seguidos: el 6.º, aun con la contraseña correcta, devuelve `429 LOGIN_BLOQUEADO` con `reintentarEnSegundos` y el mensaje "Probaste muchas veces. Esperá 15 minutos y volvé a intentar."; a los 14 minutos y medio dice "Esperá 1 minuto"; a los 15 minutos con el reloj falso vuelve a aceptar (US1-8, FR-003)
  - un login correcto reinicia el conteo: 4 fallidos, 1 correcto y 4 fallidos más no bloquean (FR-003)
  - la tabla `encargado` no tiene la contraseña legible y la tabla `sesion` no tiene el token devuelto (FR-018)
- [ ] T024 [P] [US1] Crear `api/tests/auth/sesion.test.ts`:
  - `GET /auth/sesion` sin token, con un token inventado y con `Authorization` mal formado devuelve `401 SESION_INVALIDA` (FR-006, principio XI)
  - con un token válido devuelve `200` con el `email` (US1-5, FR-004)
  - usando la sesión cada 29 días durante 90 días sigue válida, porque cada uso renueva el plazo (FR-005)
  - después de 30 días sin uso devuelve `401 SESION_INVALIDA` con "Tu sesión venció. Volvé a entrar." y la fila se borra (US1-6, FR-005)
  - dos logins crean dos sesiones válidas a la vez (varios celulares)

### Implementación de User Story 1

- [ ] T025 [P] [US1] Crear `contracts/src/auth.ts` con los esquemas de login: `loginRequest` (`email`: string con formato de email, con `trim` y minúsculas antes de validar; `contrasena`: string de 1 a 200 caracteres; mensajes de error con los textos de la tabla de `campos` del contrato), `loginResponse` (`token`: string, `email`: string) y `sesionResponse` (`email`: string); exportar los tipos con `z.infer` y reexportar desde `contracts/src/index.ts`
- [ ] T026 [US1] Crear `api/src/features/auth/auth.repository.ts` con SQL escrito a mano y el `client` de la transacción como parámetro: `buscarEncargadoPorEmailParaActualizar` (`SELECT ... FOR UPDATE`), `registrarLoginFallido` (actualiza `intentos_fallidos` y `bloqueado_hasta`), `reiniciarIntentos`, `crearSesion(encargadoId, hashToken, ahora)`, `buscarSesionPorHashToken`, `renovarSesion(id, ahora)` (`ultimo_uso = ahora`) y `borrarSesion(id)` (depende de T007, T009)
- [ ] T027 [US1] Crear `api/src/features/auth/auth.service.ts` con `login(email, contrasena)` en una sola transacción, siguiendo los estados de [data-model.md](data-model.md):
  - si `bloqueado_hasta` es posterior a ahora → `LOGIN_BLOQUEADO` con `reintentarEnSegundos` (segundos hasta `bloqueado_hasta`, redondeado hacia arriba)
  - si no existe el email → `CREDENCIALES_INVALIDAS` (calcular igual un `scrypt` para no revelar por el tiempo de respuesta si el email existe)
  - si la contraseña no coincide → `intentos_fallidos + 1`; si llega a 5, `bloqueado_hasta = ahora + 15 min` e `intentos_fallidos = 0`; responde `CREDENCIALES_INVALIDAS`
  - si coincide → `intentos_fallidos = 0`, `bloqueado_hasta = null`, crea la sesión con el hash del token y devuelve `{ token, email }`

  y `verificarSesion(token)`: busca por `hashearToken(token)`; si `ultimo_uso <= ahora - 30 días`, borra la fila y lanza `SESION_INVALIDA`; si no, renueva `ultimo_uso = ahora` y devuelve `{ sesionId, encargadoId, email }` (depende de T014, T026)
- [ ] T028 [US1] Crear `api/src/features/auth/requerir-sesion.ts`: lee `Authorization: Bearer <token>`; si falta o está mal formado responde `401 SESION_INVALIDA`; si no, llama a `verificarSesion` de `auth.service.ts` y deja `{ sesionId, encargadoId }` en `res.locals` (depende de T012, T027)
- [ ] T029 [US1] Crear `api/src/features/auth/auth.routes.ts` con `POST /auth/login` (`validar(loginRequest)` → `login` → `200`) y `GET /auth/sesion` (`requerirSesion` → `200 { email }`); montarlas en `api/src/app.ts` (depende de T025, T027, T028)
- [ ] T030 [US1] Correr `npm run test -w api`: T023 y T024 en verde
- [ ] T031 [P] [US1] Crear los hooks en `app/src/features/auth/hooks/`: `useSesion.ts` (TanStack Query: si no hay token devuelve "sin sesión" sin llamar a la API; si hay, llama a `GET /auth/sesion`) y `useLogin.ts` (mutación a `POST /auth/login`; si sale bien, guarda el token con `guardarToken` e invalida `useSesion`) (depende de T021, T025)
- [ ] T032 [US1] Crear `app/src/features/auth/pantallas/Login.tsx`: campos "Email" (`Campo`, teclado de email, sin mayúscula automática) y "Contraseña" (`CampoContrasena`) y botón "Entrar"; si falta un campo, marca cuál y no llama a la API (US1-4); muestra el `mensaje` del error de la API con `MensajeError` (US1-2, US1-3, US1-8); mientras espera, el botón muestra "Conectando..." (FR-020); ante un error de conexión conserva el email y borra solo la contraseña; muestra "Tu sesión venció. Volvé a entrar." cuando llega desde una sesión vencida (US1-6) (depende de T020, T031)
- [ ] T033 [US1] Crear las rutas de Expo Router: `app/src/app/(publico)/login.tsx` (solo renderiza `Login`; si ya hay sesión, redirige a inicio); `app/src/app/(privado)/_layout.tsx` (con `useSesion`: mientras consulta muestra "Conectando..."; sin sesión o con sesión vencida, es decir sin token o con `401 SESION_INVALIDA`, redirige a `/login`, US1-5, US1-6, US1-7; si la consulta falla por conexión, muestra "No hay conexión. Revisá internet e intentá de nuevo." con un botón "Reintentar" y nunca redirige al login); y `app/src/app/(privado)/index.tsx` como inicio provisorio con un título (lo reemplaza la primera feature de stock) (depende de T031, T032)

**Checkpoint**: la US1 funciona sola: login, sesión que se mantiene al reabrir y rutas protegidas.

---

## Phase 4: User Story 2 - Recuperar la contraseña (Priority: P2)

**Goal**: el encargado pide un código por email, lo escribe con una contraseña nueva dos veces
y vuelve a entrar con la nueva.

**Independent Test**: pedir el código, usarlo para fijar una contraseña nueva e iniciar sesión
con ella; la anterior deja de funcionar.

### Tests de la API para User Story 2

> Escribirlos primero y verificar que fallan antes de implementar.

- [ ] T034 [P] [US2] Crear `api/tests/auth/recuperacion.test.ts` para `POST /auth/recuperacion`:
  - con email registrado y sin registrar devuelve el mismo `202` con el mismo `mensaje` "Si el email está registrado, te enviamos un código. Revisalo y escribilo acá." (US2-1, FR-011)
  - con email registrado, el envío falso recibe un email a esa dirección con un código de 6 dígitos, que dice que vence en 15 minutos y qué hacer si no lo pidió (FR-010); con email no registrado no se envía nada
  - el 4.º pedido en una hora para el mismo email devuelve `429 DEMASIADOS_PEDIDOS` con `reintentarEnSegundos` y el mensaje "Ya pediste 3 códigos en la última hora. Esperá {n} minutos para pedir otro.", esté o no registrado el email (FR-014)
  - los pedidos rechazados no cuentan: con pedidos a los 0, 10 y 20 minutos, y otros rechazados a los 30 y 50, a los 60 minutos y 1 segundo vuelve a aceptar (FR-014)
  - email vacío devuelve `400 DATOS_INVALIDOS` con `campos.email` "Escribí tu email."
  - si el envío de email falla, responde `202` igual y el código no aparece en ningún log
  - `codigo_recuperacion` guarda el HMAC y nunca el código legible (FR-018)
- [ ] T035 [P] [US2] Crear `api/tests/auth/confirmar.test.ts` para `POST /auth/recuperacion/confirmar`:
  - con el código correcto devuelve `204`; la contraseña nueva entra y la anterior devuelve `401 CREDENCIALES_INVALIDAS` (US2-2, US2-3)
  - todas las sesiones abiertas antes del cambio devuelven `401 SESION_INVALIDA` (FR-017, caso borde de otro celular)
  - si el login estaba bloqueado, después del cambio se puede entrar (reinicia intentos y bloqueo)
  - pasados 15 minutos devuelve `400 CODIGO_VENCIDO` con "El código venció. Pedí uno nuevo." y la contraseña no cambia (US2-4, FR-012)
  - un código ya usado devuelve `400 CODIGO_INVALIDO` con "El código no sirve. Pedí uno nuevo." (US2-5, FR-012)
  - si se pidieron dos códigos, el primero devuelve `400 CODIGO_INVALIDO` y el segundo sirve (US2-6, FR-012)
  - 5 intentos con un código incorrecto anulan el vigente: después el código correcto devuelve `400 CODIGO_INVALIDO` (US2-7, FR-013)
  - con un email no registrado devuelve `400 CODIGO_INVALIDO`
  - `confirmacion` distinta devuelve `400 DATOS_INVALIDOS` con `campos.confirmacion` "Las contraseñas no coinciden. Escribilas de nuevo."; contraseña de 7 caracteres devuelve `400 DATOS_INVALIDOS` con `campos.contrasenaNueva` "La contraseña tiene que tener al menos 8 caracteres."; en los dos casos la contraseña no cambia (US2-8, FR-015, FR-016)
  - un código que no tiene 6 dígitos devuelve `400 DATOS_INVALIDOS` con `campos.codigo` "El código tiene 6 números. Revisalo."

### Implementación de User Story 2

- [ ] T036 [P] [US2] Agregar a `contracts/src/auth.ts` los esquemas de recuperación: `pedirCodigoRequest` (`email` con formato de email, con `trim` y minúsculas), `pedirCodigoResponse` (`mensaje`: string) y `confirmarCodigoRequest` (`email`; `codigo`: exactamente 6 dígitos; `contrasenaNueva`: de 8 a 200 caracteres; `confirmacion`: igual a `contrasenaNueva`, con el error en el campo `confirmacion`), con los textos de la tabla de `campos` del contrato
- [ ] T037 [P] [US2] Crear `api/src/features/auth/email/index.ts` con la interfaz `EnvioDeEmail { enviar({ para, asunto, texto }): Promise<void> }` y `api/src/features/auth/email/falso.ts`, que guarda los mensajes en memoria para que los tests los lean
- [ ] T038 [US2] Agregar a `api/src/features/auth/auth.repository.ts`: `contarPedidosDesde(email, desde)`, `primerPedidoDesde(email, desde)` (para calcular `reintentarEnSegundos`), `registrarPedido(email, ahora)`, `reemplazarCodigoVigente(encargadoId)` (`estado = 'reemplazado'`), `crearCodigo(encargadoId, hashCodigo, creadoEn, venceEn)`, `buscarCodigoVigenteParaActualizar(encargadoId)` (`FOR UPDATE`), `sumarIntentoFallido(codigoId)`, `marcarCodigo(codigoId, estado)`, `cambiarContrasena(encargadoId, hash)` (también `intentos_fallidos = 0` y `bloqueado_hasta = null`) y `borrarSesionesDe(encargadoId)` (depende de T026)
- [ ] T039 [US2] Agregar a `api/src/features/auth/auth.service.ts`:
  - `pedirCodigo(email)`: en una transacción cuenta los pedidos aceptados de la última hora; si ya hay 3, lanza `DEMASIADOS_PEDIDOS` sin registrar el pedido, con `reintentarEnSegundos` = hora del primer pedido de la última hora + 1 hora − ahora ([data-model.md](data-model.md)); si no, registra el pedido y, si el email existe, marca el código vigente como `reemplazado` y crea uno nuevo con `vence_en = ahora + 15 min`. Después del commit, envía el email con el código, que vence en 15 minutos y qué hacer si no lo pidió (FR-010); si el envío falla, registra el error sin el código y responde igual (contrato)
  - `confirmarCodigo(email, codigo, contrasenaNueva)`: en una transacción busca el código vigente con `FOR UPDATE`; si no hay encargado o código vigente → `CODIGO_INVALIDO`; si `vence_en <= ahora` → `CODIGO_VENCIDO`; si no coincide → suma el intento y, al llegar a 5, lo marca `anulado`; responde `CODIGO_INVALIDO`; si coincide → lo marca `usado`, cambia la contraseña, reinicia el bloqueo y borra todas las sesiones (FR-017)

  (depende de T014, T037, T038)
- [ ] T040 [US2] Verificar en la cuenta de Brevo que el remitente de `EMAIL_FROM` se puede usar sin dominio propio (riesgo de [research.md](research.md) §1). Si no se puede, frenar y avisar al usuario antes de seguir. Después, crear `api/src/features/auth/email/brevo.ts`, que implementa `EnvioDeEmail` con `fetch` a `POST https://api.brevo.com/v3/smtp/email` y `BREVO_API_KEY`, sin SDK, y que ante una respuesta que no es 2xx lanza un error sin el contenido del email; usarlo en `api/src/server.ts` (depende de T037)
- [ ] T041 [US2] Agregar a `api/src/features/auth/auth.routes.ts`: `POST /auth/recuperacion` (`validar(pedirCodigoRequest)` → `pedirCodigo` → `202`) y `POST /auth/recuperacion/confirmar` (`validar(confirmarCodigoRequest)` → `confirmarCodigo` → `204`), las dos públicas (depende de T036, T039)
- [ ] T042 [US2] Correr `npm run test -w api`: T034, T035 y los tests de US1 en verde
- [ ] T043 [P] [US2] Crear `app/src/features/auth/hooks/usePedirCodigo.ts` y `useConfirmarCodigo.ts` (mutaciones a las dos rutas de recuperación, sin token) (depende de T021, T036)
- [ ] T044 [US2] Crear `app/src/features/auth/pantallas/PedirCodigo.tsx`: campo "Email" y botón "Enviar código" ("Conectando..." mientras espera); si sale bien, muestra el `mensaje` de la API y lleva a escribir el código con el email ya cargado (US2-1); muestra el error de `DEMASIADOS_PEDIDOS` con cuánto falta; ante un error de conexión conserva el email escrito (caso borde "sin conexión") (depende de T020, T043)
- [ ] T045 [US2] Crear `app/src/features/auth/pantallas/EscribirCodigo.tsx`: campos "Código" (teclado numérico), "Contraseña nueva" y "Repetí la contraseña" (los dos con `CampoContrasena`) y botón "Guardar"; marca en el campo si las contraseñas no coinciden o tienen menos de 8 caracteres antes de llamar a la API (US2-8); muestra los errores de código vencido o inválido de la API (US2-4, US2-5, US2-6, US2-7); recuerda revisar la carpeta de spam y ofrece "Pedir un código nuevo" (caso borde "el email no llega"); ante un error de conexión conserva el código y borra solo las dos contraseñas (caso borde "sin conexión"); si sale bien, muestra un aviso de que la contraseña cambió y lleva al login (US2-2) (depende de T020, T043)
- [ ] T046 [US2] Crear las rutas `app/src/app/(publico)/recuperar.tsx` (renderiza `PedirCodigo`) y `app/src/app/(publico)/recuperar-codigo.tsx` (renderiza `EscribirCodigo` y recibe el email por parámetro), y agregar el enlace "Olvidé mi contraseña" (mínimo 48 dp) en `app/src/features/auth/pantallas/Login.tsx` (depende de T033, T044, T045)

**Checkpoint**: la US1 y la US2 funcionan cada una por su lado.

---

## Phase 5: User Story 3 - Cerrar sesión (Priority: P3)

**Goal**: el encargado toca "Cerrar sesión", vuelve al login y esa sesión queda invalidada
también en el sistema.

**Independent Test**: con la sesión iniciada, cerrar sesión, volver al login y, al reabrir la
app, que siga pidiendo email y contraseña.

### Tests de la API para User Story 3

- [ ] T047 [P] [US3] Crear `api/tests/auth/logout.test.ts`:
  - `POST /auth/logout` sin token devuelve `401 SESION_INVALIDA` (principio XI)
  - con token válido devuelve `204` y después el mismo token devuelve `401` en `GET /auth/sesion` (US3-3, FR-008)
  - cerrar una sesión no cierra la de otro celular

### Implementación de User Story 3

- [ ] T048 [US3] Agregar `logout(sesionId)` en `api/src/features/auth/auth.service.ts`, que borra esa sesión con `borrarSesion`, y la ruta `POST /auth/logout` (`requerirSesion` → `logout` → `204`) en `api/src/features/auth/auth.routes.ts` (depende de T026, T028, T029)
- [ ] T049 [US3] Correr `npm run test -w api`: T047 y todos los tests anteriores en verde
- [ ] T050 [P] [US3] Crear `app/src/features/auth/hooks/useLogout.ts`: mutación a `POST /auth/logout`; al terminar, aunque la API responda 401, borra el token con `borrarToken`, limpia la caché de TanStack Query y lleva al login (depende de T021)
- [ ] T051 [US3] Agregar el botón "Cerrar sesión" (componente `Boton`, sin confirmación según la spec) en `app/src/app/(privado)/index.tsx`, que usa `useLogout` (US3-1, US3-2) (depende de T033, T050)

**Checkpoint**: las tres historias funcionan cada una por su lado.

---

## Phase 6: Polish y validación

**Purpose**: verificar la feature completa contra la spec y la constitución.

- [ ] T052 [P] Crear `specs/001-auth/checklists/interfaz.md` con un ítem por cada criterio de interfaz para que el usuario lo marque en el celular: US1-1 a US1-8, US2-1 a US2-8, US3-1 y US3-2, los casos borde (API despertando, sin conexión, sesión vencida durante el uso, email que no llega) y FR-020, FR-021 y el principio III (48 dp, 16 pt), siguiendo la validación manual de [quickstart.md](quickstart.md)
- [ ] T053 [P] Revisar con el subagente `disenador` las pantallas `Login`, `PedirCodigo`, `EscribirCodigo` y el inicio provisorio contra `docs/diseno.md`, y corregir lo que no respete los tokens
- [ ] T054 Revisar que cada fila de la tabla "Validación automática" de [quickstart.md](quickstart.md) tenga al menos un test, y correr `npm run typecheck` y `npm run test` en verde
- [ ] T055 Buscar en `api/src/` cualquier `console.log` o registro que pueda incluir contraseñas, tokens o códigos, y que ningún error devuelva stack traces ni SQL (FR-018, principio IX)
- [ ] T056 Revisar que no haya código que no salga de ninguna tarea, que ninguna feature importe de otra y que `shared/` solo tenga lo que usan dos o más features (principio VII)
- [ ] T057 Pasarle al usuario `checklists/interfaz.md` y esperar a que la marque probando el APK o Expo Go en el celular
- [ ] T058 Con la checklist marcada y el OK del usuario, abrir el PR de la rama `auth` a `main` que incluya `specs/001-auth/` (spec, plan y tareas) y el código (principio IX)

---

## Dependencies & Execution Order

### Dependencias entre fases

- **Setup (Phase 1)**: sin dependencias.
- **Foundational (Phase 2)**: depende del Setup. Bloquea todas las historias.
- **US1 (Phase 3)**: depende de la Phase 2.
- **US2 (Phase 4)**: depende de la Phase 2. En la API es independiente de la US1; en la app, el enlace "Olvidé mi contraseña" (T046) va en la pantalla de login de la US1.
- **US3 (Phase 5)**: depende de la Phase 2 y de `requerir-sesion` y el inicio provisorio de la US1 (T028, T029, T033).
- **Polish (Phase 6)**: depende de las historias que se entreguen.

### Dentro de cada historia

- Los tests se escriben primero y tienen que fallar antes de implementar.
- Contratos → repositorio → servicio → rutas → tests en verde → hooks → pantallas → rutas de la app.
- `auth.repository.ts`, `auth.service.ts`, `auth.routes.ts` y `contracts/src/auth.ts` se tocan en varias historias: esas tareas van en orden, nunca en paralelo.

### Orden de prioridad

Una tarea por vez, en orden de ID: P1 → P2 → P3 (AGENTS.md).

---

## Parallel Example: User Story 1

```bash
# Tests de la US1 juntos:
Task: "Crear api/tests/auth/login.test.ts"
Task: "Crear api/tests/auth/sesion.test.ts"

# Contrato en paralelo con los tests:
Task: "Crear contracts/src/auth.ts con los esquemas de login"
```

## Parallel Example: User Story 2

```bash
# Tests y piezas sin dependencias entre sí:
Task: "Crear api/tests/auth/recuperacion.test.ts"
Task: "Crear api/tests/auth/confirmar.test.ts"
Task: "Agregar los esquemas de recuperación a contracts/src/auth.ts"
Task: "Crear api/src/features/auth/email/index.ts y falso.ts"
```

---

## Implementation Strategy

### MVP primero (solo US1)

1. Phase 1: Setup.
2. Phase 2: Foundational, con `docs/diseno.md` aprobado.
3. Phase 3: US1.
4. **Frenar y validar**: tests de la US1 en verde y los ítems de la US1 de la checklist marcados por el usuario.

### Entrega incremental

1. Setup + Foundational → base lista.
2. US1 → validar → MVP.
3. US2 → validar.
4. US3 → validar.
5. Polish → checklist completa → PR con la spec (T058, principio IX).

---

## Notes

- [P] = otro archivo, sin dependencias pendientes.
- Una tarea se marca hecha solo cuando cumple sus criterios: tests de la API en verde y, si tiene criterios de interfaz, la checklist marcada por el usuario.
- Si aparece un caso que la spec no cubre, frenar: primero se agrega a la spec.
- Commitear después de cada tarea o grupo lógico.
