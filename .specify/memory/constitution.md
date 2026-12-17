# Constitución de Otedesa Depósito

App para que el encargado de Otedesa administre desde el celular el stock del depósito:
ingresos, retiros por obra y costos. Producto y alcance: `docs/vision.md`.

## Core Principles

### I. TypeScript estricto

La app y la API MUST usar TypeScript en modo estricto. Está prohibido usar `any`.

### II. La API valida las reglas de negocio

Toda regla de negocio MUST validarse en la API. La app MAY repetir una validación para
mostrar el error al instante, pero nunca es la única que valida.

**Por qué:** hoy se puede anotar cualquier número; la API es la única garantía de que el
stock sea confiable.

### III. Tamaños para usar en la obra

- Todo elemento que se toca MUST medir al menos 48 dp.
- El texto MUST tener como mínimo 16 pt.
- Los números de stock MUST mostrarse en 20 pt como mínimo.

### IV. Errores sin términos técnicos

Los mensajes de error MUST NOT usar términos técnicos y MUST decir qué hacer para
resolverlo.

### V. Confirmar lo que no se deshace

Toda acción que no se puede deshacer MUST pedir confirmación antes de ejecutarse.

### VI. Terminado es cumplir la spec

Una tarea está terminada solo cuando el código cumple los criterios de aceptación de la
spec que cubre.

- Los criterios de negocio MUST verificarse con tests de la API.
- Los criterios de interfaz MUST verificarse revisando la pantalla contra la spec.
- Si un criterio no se cumple, la tarea no está terminada.

### VII. Arquitectura por feature

Rige en la app y en la API.

- El código de cada feature MUST vivir en `app/src/features/<feature>/` y
  `api/src/features/<feature>/` (por ejemplo `obras`, `ingresos`, `retiros`, `stock`, `auth`).
- Una feature MUST NOT importar código de otra feature.
- Lo que usan dos o más features MUST ir en `app/src/shared/` o `api/src/shared/`.
- El código que usa una sola feature MUST NOT ir a `shared/`.

### VIII. Calidad de datos y seguridad

- Todo lo que entra a la API MUST validarse con Zod antes de llegar al servicio.
- Todo movimiento de stock MUST ocurrir dentro de una transacción.
- La base de datos MUST impedir cantidades ≤ 0 y stock negativo mediante restricciones.
- Los precios MUST guardarse como `numeric`, nunca como `float`.

**Por qué:** el stock y los costos de obra son el núcleo del producto; un error de datos
no se detecta hasta que falta material.

### IX. Convenciones de código

App:

- Los datos que vienen de la API MUST manejarse con TanStack Query y MUST NOT copiarse
  a un estado global.
- Los componentes MUST NOT llamar a la API directamente: usan hooks de su feature.
- El token de sesión MUST guardarse en `expo-secure-store`, nunca en AsyncStorage.

API:

- Cada feature MUST separarse en capas: ruta → servicio → acceso a datos. Las reglas de
  negocio viven en el servicio.
- Las respuestas de error MUST NOT incluir stack traces ni errores de SQL.

Base de datos y repo:

- Los cambios de esquema MUST hacerse solo con migraciones versionadas.
- Cada feature MUST entregarse en un PR que incluya su spec.

### X. Secretos y datos en un repo público

El repo es público: todo lo que se commitea lo puede leer cualquiera.

- MUST NOT commitearse secretos ni archivos `.env`. `app/` y `api/` MUST tener un
  `.env.example` con todas las claves y sin valores.
- Los secretos de producción MUST vivir solo en Render y en los Secrets de GitHub Actions.
- Las variables `EXPO_PUBLIC_*` MUST NOT contener secretos: quedan dentro del APK.
- Seeds, tests, capturas y ejemplos MUST usar datos ficticios. Nada de nombres, obras,
  proveedores ni precios reales.
- Los backups MUST NOT subirse al repo ni quedar descargables públicamente.

### XI. Autenticación

- Las contraseñas MUST guardarse hasheadas. MUST NOT guardarse, loguearse ni devolverse
  en texto plano.
- Todo endpoint MUST exigir un token válido, salvo login y recuperar contraseña. Cada
  feature MUST tener un test que verifique la respuesta 401 sin token.
- El token de sesión MUST tener vencimiento. La duración se define en el plan de `auth`.
- El código para recuperar la contraseña MUST vencer, MUST servir una sola vez y MUST
  guardarse hasheado.

### XII. Contratos entre app y API

- Los esquemas Zod de requests y responses MUST definirse una sola vez en `contracts/`.
  La app y la API MUST importarlos de ahí.
- Los tipos MUST inferirse con `z.infer`. MUST NOT escribirse a mano tipos que dupliquen
  un esquema.
- `contracts/` MUST contener solo esquemas y tipos, y MUST NOT importar de `app/` ni de
  `api/`.
- Los valores `numeric` (como los precios) MUST viajar en JSON como string decimal, nunca
  como `number`.

**Por qué:** Postgres devuelve `numeric` como string; si un lado lo trata como número, los
costos se rompen sin aviso.

### XIII. Fechas

- Las fechas MUST guardarse como `timestamptz`.
- La fecha de cada movimiento MUST asignarla la API, salvo que la spec pida que la cargue
  el usuario.
- La API MUST enviar las fechas en ISO 8601 con zona horaria.
- La app MUST mostrarlas en hora de Argentina (`America/Argentina/Buenos_Aires`), con
  formato dd/mm/aaaa.

**Por qué:** el servidor corre en UTC; sin esta regla, un retiro hecho a la noche queda
con la fecha del día siguiente.

## Stack

- **App:** React Native con Expo y TypeScript. Se distribuye como APK para Android.
- **Estilos:** NativeWind.
- **Datos del servidor en la app:** TanStack Query.
- **Validación en la API:** Zod.
- **API:** Node + Express + TypeScript.
- **Base de datos:** PostgreSQL en Neon.
- **Hosting de la API:** Render, plan gratis.
- **Backups:** `pg_dump` semanal con GitHub Actions.
- **Monorepo:** `app/` (Expo), `api/` (Express), `contracts/` (esquemas Zod compartidos),
  `docs/`.

## Límites

- Solo se usan servicios con plan gratis.
- No se agregan dependencias sin justificarlas en el plan.
- Mientras la API se despierta, la app MUST mostrar "Conectando..." en vez de quedarse
  congelada.

## Governance

- Esta constitución prevalece sobre `MEMORY.md` y sobre cualquier otra práctica. Si un plan
  no puede cumplir una regla, se frena y se explica por qué antes de seguir.
- Solo el usuario modifica esta constitución. Cada cambio actualiza la versión y la fecha de
  última enmienda.
- Versionado semántico: MAJOR si se quita o redefine un principio; MINOR si se agrega un
  principio o sección; PATCH si solo se aclara la redacción.
- Cada plan MUST verificar el cumplimiento de esta constitución, y cada validación revisa
  que las tareas terminadas la respeten.
- La guía de trabajo diaria está en `AGENTS.md`.

**Version**: 2.0.0 | **Ratified**: 2026-12-17 | **Last Amended**: 2026-12-17
