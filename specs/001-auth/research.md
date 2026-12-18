# Investigación: Autenticación del encargado

Decisiones técnicas del plan de `001-auth`. Cada una dice qué se eligió, por qué y qué más
se evaluó. Como es la primera feature, también fija las bases del monorepo.

## 1. Envío del código por email

- **Decisión**: Brevo, plan gratis, por su API HTTP (`POST https://api.brevo.com/v3/smtp/email`)
  usando `fetch` nativo de Node. Sin SDK. El remitente es un email propio verificado en Brevo,
  sin dominio propio (lo eligió el usuario el 2026-12-17).
- **Por qué**: Render gratis bloquea los puertos SMTP 25, 465 y 587 desde septiembre de 2025,
  así que el email tiene que salir por HTTPS. Brevo gratis permite 300 emails por día y tiene
  API HTTP. Con `fetch` no se agrega ninguna dependencia.
- **Riesgos aceptados**:
  - Sin dominio propio, el email puede llegar a spam. La spec ya cubre el caso "el email no
    llega" (pedir otro y revisar spam).
  - El plan gratis agrega la leyenda "Sent with Brevo".
  - Hay que verificar en Brevo que el remitente elegido se pueda usar sin dominio. Si no se
    puede, se vuelve a decidir antes de implementar la tarea de envío.
- **Alternativas evaluadas**:
  - SMTP (Gmail u otro) con `nodemailer`: bloqueado en Render gratis.
  - Resend: sin dominio propio solo envía a la dirección de la cuenta de Resend.
  - Pasar a un plan pago de Render para usar SMTP: viola "solo servicios con plan gratis".

Fuentes: [changelog de Render](https://render.com/changelog/free-web-services-will-no-longer-allow-outbound-traffic-to-smtp-ports),
[límites del plan gratis de Brevo](https://help.brevo.com/hc/en-us/articles/208580669),
[restricción de Resend sin dominio](https://resend.com/docs/knowledge-base/403-error-resend-dev-domain).

## 2. Sesiones

- **Decisión**: token opaco de 32 bytes aleatorios (`crypto.randomBytes`), enviado en
  `Authorization: Bearer`. En la base se guarda solo su SHA-256. Cada request autenticado
  actualiza `ultimo_uso`; la sesión vence cuando pasan 30 días desde `ultimo_uso`.
- **Por qué**: la spec pide invalidar la sesión en el servidor al cerrar sesión (FR-008) y
  cerrar todas al cambiar la contraseña (FR-017). Con una tabla de sesiones alcanza con borrar
  filas. La renovación por uso (Clarifications) es actualizar una columna.
- **Alternativas evaluadas**: JWT. Para invalidarlo hace falta igual una lista en la base, y
  suma una dependencia y la rotación de claves sin ganar nada con un solo usuario.

## 3. Hash de contraseñas

- **Decisión**: `scrypt` de `node:crypto`, con sal aleatoria de 16 bytes por contraseña. Se
  guarda como `scrypt$N$r$p$sal$hash`. La comparación usa `timingSafeEqual`.
- **Por qué**: cumple el principio XI sin agregar dependencias nativas, que complican el build
  en Render.
- **Alternativas evaluadas**: `argon2` y `bcrypt`. Son igual de válidos, pero suman una
  dependencia nativa sin una ventaja que importe para un solo usuario.

## 4. Código de recuperación

- **Decisión**: 6 dígitos generados con `crypto.randomInt`. Se guarda el HMAC-SHA256 del
  código con un secreto del servidor (`RECOVERY_CODE_SECRET`).
- **Por qué**: 6 dígitos se escriben fácil en el celular. Como 6 dígitos tienen pocas
  combinaciones, un SHA-256 simple se podría adivinar si se filtrara la base; el HMAC con un
  secreto que no está en la base lo impide. Con 5 intentos por código y 3 códigos por hora,
  adivinarlo en línea es inviable.
- **Alternativas evaluadas**: link mágico por email. Necesita abrir la app desde el email
  (deep links en el APK), lo que suma configuración sin necesidad.

## 5. Límites de intentos

- **Decisión**: se guardan en la base, no en memoria.
  - Login: `intentos_fallidos` y `bloqueado_hasta` en la fila del encargado.
  - Pedidos de código: tabla `pedidos_recuperacion` con el email normalizado. Se cuenta igual
    aunque el email no esté registrado, así la respuesta no revela si existe (FR-011).
- **Por qué**: Render gratis duerme y reinicia el proceso; un contador en memoria se pierde.
  No hace falta una dependencia como `express-rate-limit`.
- **Riesgo aceptado**: quien conozca el email puede bloquear el login 15 minutos con 5 intentos.
  La spec ya eligió un bloqueo temporal para que nunca sea permanente.

## 6. Acceso a datos y migraciones

- **Decisión**: `pg` (node-postgres) con SQL escrito a mano en la capa de acceso a datos, y
  `node-pg-migrate` para las migraciones versionadas.
- **Por qué**: el principio VIII pide restricciones en la base y transacciones; con SQL directo
  se ven y se prueban. `node-pg-migrate` cumple "migraciones versionadas" (principio IX).
- **Alternativas evaluadas**: Prisma y Drizzle. Son útiles, pero ocultan el SQL y las
  restricciones que la constitución pide controlar, y suman más dependencias.

## 7. Tests de la API

- **Decisión**: Vitest + Supertest contra una base Postgres real.
  - Local: una rama `test` de Neon (gratis).
  - CI: Postgres como servicio en GitHub Actions.
  - El reloj y el envío de email se inyectan, así los tests controlan el tiempo (vencimientos
    de 15 minutos y 30 días) y leen el código enviado sin usar Brevo.
- **Por qué**: el principio VI exige tests de la API para los criterios de negocio, y las
  restricciones y transacciones solo se prueban con una base real.
- **Alternativas evaluadas**: base en memoria (`pg-mem`): no se comporta igual que Postgres.

## 8. Monorepo y contratos

- **Decisión**: npm workspaces con `app`, `api` y `contracts`. `contracts` es el paquete
  `@otedesa/contracts`, con solo esquemas Zod y tipos (principio XII). La API lo compila con
  referencias de proyecto de TypeScript; la app lo toma como fuente desde Metro.
- **Por qué**: npm ya viene con Node y Expo soporta workspaces sin configuración extra.
- **Alternativas evaluadas**: pnpm o Turborepo: suman herramientas sin necesidad para 3 paquetes.

## 9. App: navegación, sesión y "Conectando..."

- **Decisión**:
  - Expo Router con dos grupos de rutas: `(publico)` para login y recuperar contraseña, y
    `(privado)` para el resto, protegido por la sesión.
  - El token se guarda en `expo-secure-store` (principio IX).
  - Si hay sesión, se consulta con TanStack Query (`GET /auth/sesion`), sin estado global.
  - Un cliente HTTP compartido agrega el token, espera hasta 70 segundos (Render tarda unos 50
    en despertar) y ante un 401 borra el token y vuelve al login con "Tu sesión venció.
    Volvé a entrar.".
  - Mientras una mutación está pendiente, el botón muestra "Conectando..." y queda deshabilitado
    (FR-020).
- **Por qué**: Expo Router es la navegación por defecto de Expo y permite proteger rutas por grupo.
- **Alternativas evaluadas**: React Navigation sola: más configuración manual para lo mismo.

## 10. Variables de entorno

- **Decisión**: Node 24 lee `.env` con `--env-file`, sin `dotenv`. Las variables se validan con
  Zod al arrancar y la API no arranca si falta alguna.
- API: `DATABASE_URL`, `BREVO_API_KEY`, `EMAIL_FROM`, `RECOVERY_CODE_SECRET`, `PORT`.
- App: `EXPO_PUBLIC_API_URL` (no es secreta, queda dentro del APK).
