# Modelo de datos: Autenticación del encargado

Todas las fechas son `timestamptz` (principio XIII). Los nombres van en español, como el
dominio. Las tablas se crean con una migración versionada (principio IX).

## encargado

El único usuario. Se crea con el script `crear-encargado`, nunca desde la app.

| Campo | Tipo | Reglas |
|---|---|---|
| `id` | `uuid` | Clave primaria. |
| `email` | `text` | Obligatorio. Se guarda normalizado: minúsculas y sin espacios en los bordes. Único. `CHECK (email = lower(btrim(email)))`. |
| `hash_contrasena` | `text` | Obligatorio. Formato `scrypt$N$r$p$sal$hash`. Nunca se devuelve. |
| `intentos_fallidos` | `integer` | Obligatorio, por defecto 0. `CHECK (intentos_fallidos >= 0)`. |
| `bloqueado_hasta` | `timestamptz` | Opcional. Si es posterior a ahora, no se puede iniciar sesión. |
| `creado_en` | `timestamptz` | Obligatorio, por defecto `now()`. |

Para que nunca haya más de un encargado: índice único sobre una expresión constante,
`CREATE UNIQUE INDEX encargado_unico ON encargado ((true))`.

**Estados del login**:

- Login fallido: `intentos_fallidos + 1`. Si llega a 5, `bloqueado_hasta = ahora + 15 min` e
  `intentos_fallidos = 0`.
- Login correcto: `intentos_fallidos = 0`, `bloqueado_hasta = null`.
- Contraseña cambiada: también reinicia los dos campos.

## sesion

Un acceso abierto en un celular. Puede haber varias a la vez.

| Campo | Tipo | Reglas |
|---|---|---|
| `id` | `uuid` | Clave primaria. |
| `encargado_id` | `uuid` | Obligatorio. Referencia a `encargado(id)`, `ON DELETE CASCADE`. |
| `hash_token` | `text` | Obligatorio y único. SHA-256 del token en hexadecimal. |
| `creada_en` | `timestamptz` | Obligatorio, por defecto `now()`. |
| `ultimo_uso` | `timestamptz` | Obligatorio, por defecto `now()`. `CHECK (ultimo_uso >= creada_en)`. |

**Vigencia**: la sesión es válida si `ultimo_uso > ahora - 30 días`. Cada request autenticado
actualiza `ultimo_uso = ahora`. Las vencidas se borran al encontrarlas.

**Fin de la sesión**:

- Cerrar sesión: se borra esa fila.
- Cambiar la contraseña: se borran todas las filas del encargado, en la misma transacción.

## codigo_recuperacion

Un código de un solo uso para fijar una contraseña nueva.

| Campo | Tipo | Reglas |
|---|---|---|
| `id` | `uuid` | Clave primaria. |
| `encargado_id` | `uuid` | Obligatorio. Referencia a `encargado(id)`, `ON DELETE CASCADE`. |
| `hash_codigo` | `text` | Obligatorio. HMAC-SHA256 del código con `RECOVERY_CODE_SECRET`. |
| `creado_en` | `timestamptz` | Obligatorio, por defecto `now()`. |
| `vence_en` | `timestamptz` | Obligatorio, `creado_en + 15 min`. `CHECK (vence_en > creado_en)`. |
| `intentos_fallidos` | `integer` | Obligatorio, por defecto 0. `CHECK (intentos_fallidos BETWEEN 0 AND 5)`. |
| `estado` | `text` | Obligatorio. `CHECK (estado IN ('vigente', 'usado', 'reemplazado', 'anulado'))`. |

Solo puede haber un código vigente por encargado:
`CREATE UNIQUE INDEX codigo_vigente_unico ON codigo_recuperacion (encargado_id) WHERE estado = 'vigente'`.

**Estados**:

```text
vigente ──(se usa bien)──────────────▶ usado
vigente ──(se pide otro código)──────▶ reemplazado
vigente ──(5.º intento fallido)──────▶ anulado
vigente ──(pasan 15 min)─────────────▶ sigue "vigente" en la base, pero se rechaza como vencido
```

Pedir un código nuevo marca el anterior como `reemplazado` y crea el nuevo en la misma
transacción.

## pedido_recuperacion

Registro de pedidos de código aceptados, para limitar 3 por hora (FR-014). Un pedido rechazado
por el límite no se registra, así el bloqueo nunca dura más de lo que se informa. Se guarda
aunque el email no esté registrado, así el límite no revela si existe.

`reintentarEnSegundos` = hora del primer pedido de la última hora + 1 hora − ahora.

| Campo | Tipo | Reglas |
|---|---|---|
| `id` | `bigint` | Clave primaria, generada. |
| `email` | `text` | Obligatorio, normalizado. `CHECK (email = lower(btrim(email)))`. |
| `pedido_en` | `timestamptz` | Obligatorio, por defecto `now()`. |

Índice: `(email, pedido_en)`. Las filas de más de 1 hora no se usan y pueden borrarse.

## Transacciones

| Operación | Qué pasa dentro de una sola transacción |
|---|---|
| Login | Leer al encargado con `FOR UPDATE`, actualizar intentos o bloqueo, crear la sesión. |
| Pedir código | Contar los pedidos aceptados de la última hora; si ya hay 3, rechazar sin registrar. Si no, registrar el pedido, reemplazar el código vigente y crear el nuevo. El email se envía después del commit. |
| Confirmar código | Leer el código con `FOR UPDATE`, sumar el intento fallido o marcarlo usado, cambiar la contraseña, reiniciar el bloqueo y borrar todas las sesiones. |
