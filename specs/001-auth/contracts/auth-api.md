# Contrato de la API: autenticación

Base: `EXPO_PUBLIC_API_URL`. Todo va y vuelve en JSON. Los esquemas Zod de cada request y
response se definen una sola vez en `contracts/src/auth.ts` (principio XII); esta página
describe su forma.

## Formato de error común

Toda respuesta de error usa este cuerpo. `mensaje` ya está en español, sin términos técnicos
y dice qué hacer (FR-019). Nunca incluye stack traces ni errores de SQL.

```json
{ "error": { "codigo": "CREDENCIALES_INVALIDAS", "mensaje": "Email o contraseña incorrectos. Revisalos e intentá de nuevo." } }
```

Cuando hay que esperar, se agrega `reintentarEnSegundos` (entero) dentro de `error`.

| `codigo` | HTTP | Cuándo |
|---|---|---|
| `DATOS_INVALIDOS` | 400 | El cuerpo no cumple el esquema. Incluye `campos`: un objeto de campo → mensaje. |
| `SESION_INVALIDA` | 401 | Falta el token, no existe o venció. Mensaje: "Tu sesión venció. Volvé a entrar." |
| `CREDENCIALES_INVALIDAS` | 401 | Email no registrado o contraseña incorrecta (mismo mensaje en los dos casos). |
| `LOGIN_BLOQUEADO` | 429 | 5 intentos fallidos seguidos. Incluye `reintentarEnSegundos`. |
| `DEMASIADOS_PEDIDOS` | 429 | Más de 3 pedidos de código en una hora para ese email. Incluye `reintentarEnSegundos`. |
| `CODIGO_VENCIDO` | 400 | El código existe y está vigente pero pasaron 15 minutos. "El código venció. Pedí uno nuevo." |
| `CODIGO_INVALIDO` | 400 | El código no coincide, ya se usó, fue reemplazado o anulado, o el email no está registrado. |

### Mensajes

Textos exactos de `mensaje`. Los tests los verifican literalmente. `{n}` son los minutos que
faltan, redondeados hacia arriba; con 1 se escribe "1 minuto".

| Caso | `mensaje` |
|---|---|
| `SESION_INVALIDA` | "Tu sesión venció. Volvé a entrar." |
| `CREDENCIALES_INVALIDAS` | "Email o contraseña incorrectos. Revisalos e intentá de nuevo." |
| `LOGIN_BLOQUEADO` | "Probaste muchas veces. Esperá {n} minutos y volvé a intentar." |
| `DEMASIADOS_PEDIDOS` | "Ya pediste 3 códigos en la última hora. Esperá {n} minutos para pedir otro." |
| `CODIGO_VENCIDO` | "El código venció. Pedí uno nuevo." |
| `CODIGO_INVALIDO` | "El código no sirve. Pedí uno nuevo." |
| `DATOS_INVALIDOS` | "Revisá los datos marcados e intentá de nuevo." |
| Error inesperado (500) | "Algo salió mal. Intentá de nuevo en unos minutos." |

Mensajes de `campos` en `DATOS_INVALIDOS`:

| Campo y caso | Mensaje |
|---|---|
| `email` vacío | "Escribí tu email." |
| `email` sin formato de email | "El email no es válido. Revisalo." |
| `contrasena` vacía | "Escribí tu contraseña." |
| `contrasenaNueva` con menos de 8 caracteres | "La contraseña tiene que tener al menos 8 caracteres." |
| `confirmacion` distinta | "Las contraseñas no coinciden. Escribilas de nuevo." |
| `codigo` sin 6 dígitos | "El código tiene 6 números. Revisalo." |

## Rutas públicas

### `POST /auth/login`

Request:

```json
{ "email": "encargado@ejemplo.com", "contrasena": "texto" }
```

- `email`: string con formato de email; se normaliza antes de buscar.
- `contrasena`: string de 1 a 200 caracteres.

Respuestas:

- `200`: `{ "token": "string", "email": "encargado@ejemplo.com" }`
- `400 DATOS_INVALIDOS`, `401 CREDENCIALES_INVALIDAS`, `429 LOGIN_BLOQUEADO`

### `POST /auth/recuperacion`

Pide un código. Responde igual esté o no registrado el email (FR-011).

Request: `{ "email": "encargado@ejemplo.com" }`

Respuestas:

- `202`: `{ "mensaje": "Si el email está registrado, te enviamos un código. Revisalo y escribilo acá." }`
- `400 DATOS_INVALIDOS`, `429 DEMASIADOS_PEDIDOS`

Si Brevo falla, la API registra el error sin el código y responde `202` igual, para no revelar
si el email existe.

### `POST /auth/recuperacion/confirmar`

Request:

```json
{ "email": "encargado@ejemplo.com", "codigo": "123456", "contrasenaNueva": "texto", "confirmacion": "texto" }
```

- `codigo`: exactamente 6 dígitos.
- `contrasenaNueva`: de 8 a 200 caracteres (FR-016).
- `confirmacion`: tiene que ser igual a `contrasenaNueva` (FR-015); si no, `DATOS_INVALIDOS`
  con el error en el campo `confirmacion`.

Respuestas:

- `204`: contraseña cambiada; todas las sesiones quedaron cerradas (FR-017).
- `400 DATOS_INVALIDOS`, `400 CODIGO_VENCIDO`, `400 CODIGO_INVALIDO`

## Rutas privadas

Exigen `Authorization: Bearer <token>`. Sin token válido responden `401 SESION_INVALIDA`
(principio XI). Cada uso renueva la sesión por 30 días.

### `GET /auth/sesion`

La app la llama al abrir para saber si la sesión sigue vigente.

- `200`: `{ "email": "encargado@ejemplo.com" }`
- `401 SESION_INVALIDA`

### `POST /auth/logout`

- `204`: la sesión de ese token quedó borrada (FR-008).
- `401 SESION_INVALIDA`
