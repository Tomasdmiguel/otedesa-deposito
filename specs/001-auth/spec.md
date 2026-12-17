# Feature Specification: Autenticación del encargado

**Feature Branch**: `001-auth`

**Created**: 2026-12-17

**Status**: Draft

**Input**: User description: "Autenticación del encargado de Otedesa: iniciar sesión con usuario y contraseña, cerrar sesión y recuperar la contraseña si la olvidó. Hay un solo usuario y se crea directo en la base de datos: no hay registro. Fuera de alcance: registro, varios usuarios, roles y permisos, login con Google."

## Clarifications

### Session 2026-12-17

- Q: ¿Por qué medio le llega al encargado el código para recuperar la contraseña? → A: Por email.
- Q: ¿Cuánto tiempo puede pasar sin que la app le vuelva a pedir la contraseña? → A: 30 días
  sin usar la app; cada uso renueva el plazo.
- Q: ¿El encargado puede cambiar su contraseña desde la app con la sesión iniciada? → A: No,
  queda fuera de la v1; solo se cambia con "Olvidé mi contraseña".
- Q: ¿Con qué dato inicia sesión el encargado? → A: Con su email y su contraseña, para que
  sepa qué escribir al recuperar la contraseña. No hay un nombre de usuario aparte.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Iniciar sesión (Priority: P1)

El encargado abre la app, escribe su email y su contraseña, y entra a la pantalla de
inicio. Mientras no cierre sesión ni venza la sesión, al volver a abrir la app entra directo,
sin escribir de nuevo la contraseña.

**Why this priority**: sin iniciar sesión no se puede usar ninguna otra parte de la app, y
nadie más que el encargado debe poder ver o cambiar el stock.

**Independent Test**: con el encargado creado en la base de datos, se inicia sesión con datos
correctos y se llega a la pantalla de inicio; con datos incorrectos se queda en la pantalla
de login con un mensaje claro.

**Acceptance Scenarios**:

1. **Given** el encargado no inició sesión, **When** escribe su email y contraseña correctos
   y toca "Entrar", **Then** ve la pantalla de inicio.
2. **Given** el encargado no inició sesión, **When** escribe una contraseña incorrecta,
   **Then** sigue en la pantalla de login y ve "Email o contraseña incorrectos. Revisalos e
   intentá de nuevo."
3. **Given** el encargado escribe un email que no está registrado, **When** toca "Entrar", **Then** ve
   el mismo mensaje que con una contraseña incorrecta.
4. **Given** falta completar el email o la contraseña, **When** toca "Entrar", **Then** ve qué
   campo falta completar y no se intenta iniciar sesión.
5. **Given** el encargado usó la app hace menos de 30 días, **When** la vuelve a abrir,
   **Then** entra directo a la pantalla de inicio.
6. **Given** el encargado no usó la app durante más de 30 días, **When** la vuelve a abrir,
   **Then** ve la pantalla de login con el mensaje "Tu sesión venció. Volvé a entrar."
7. **Given** el encargado no inició sesión, **When** intenta abrir cualquier pantalla que no
   sea login o recuperar contraseña, **Then** ve la pantalla de login.
8. **Given** hubo 5 intentos fallidos seguidos, **When** intenta otra vez, **Then** el sistema
   no lo deja probar durante 15 minutos y le dice cuánto falta para volver a intentar.

---

### User Story 2 - Recuperar la contraseña (Priority: P2)

El encargado olvidó su contraseña. Desde la pantalla de login pide recuperarla, recibe un
código, lo escribe junto con una contraseña nueva y vuelve a entrar.

**Why this priority**: hay un solo usuario y no hay administrador en la app. Si el encargado
olvida la contraseña y no puede recuperarla, nadie puede usar la app hasta que alguien
cambie la contraseña a mano en la base de datos.

**Independent Test**: se pide recuperar la contraseña, se usa el código recibido para fijar
una nueva, y se inicia sesión con la nueva; la anterior deja de funcionar.

**Acceptance Scenarios**:

1. **Given** el encargado está en la pantalla de login, **When** toca "Olvidé mi contraseña" y
   escribe su email, **Then** recibe un código de recuperación en ese email y ve "Si el
   email está registrado, te enviamos un código. Revisalo y escribilo acá."
2. **Given** el encargado recibió un código, **When** escribe el código y una contraseña nueva
   válida dos veces, **Then** la contraseña cambia, ve un aviso de que la cambió y entra a la
   pantalla de login para iniciar sesión con la nueva.
3. **Given** la contraseña cambió, **When** intenta iniciar sesión con la anterior, **Then**
   ve el mensaje de email o contraseña incorrectos.
4. **Given** el código ya venció (pasaron más de 15 minutos), **When** lo escribe, **Then** ve
   "El código venció. Pedí uno nuevo." y la contraseña no cambia.
5. **Given** el código ya se usó una vez, **When** lo escribe de nuevo, **Then** ve que el código
   no sirve y que tiene que pedir uno nuevo.
6. **Given** el encargado pidió dos códigos, **When** escribe el primero, **Then** no sirve: solo
   vale el último código pedido.
7. **Given** escribió mal el código 5 veces, **When** intenta de nuevo, **Then** el código queda
   anulado y tiene que pedir uno nuevo.
8. **Given** las dos contraseñas nuevas no coinciden o la nueva no cumple el mínimo, **When**
   toca "Guardar", **Then** ve qué tiene que corregir y la contraseña no cambia.

---

### User Story 3 - Cerrar sesión (Priority: P3)

El encargado toca "Cerrar sesión" y la app vuelve a la pantalla de login. Para entrar de nuevo
tiene que escribir su email y contraseña.

**Why this priority**: es útil si presta o cambia el celular, pero el uso diario no depende
de esto.

**Independent Test**: con la sesión iniciada, se toca "Cerrar sesión", se vuelve al login y
al reabrir la app sigue pidiendo email y contraseña.

**Acceptance Scenarios**:

1. **Given** el encargado inició sesión, **When** toca "Cerrar sesión", **Then** ve la pantalla
   de login.
2. **Given** el encargado cerró sesión, **When** vuelve a abrir la app, **Then** ve la pantalla
   de login.
3. **Given** el encargado cerró sesión, **When** alguien intenta usar la sesión anterior,
   **Then** el sistema la rechaza.

---

### Edge Cases

- **El sistema está despertando**: al tocar "Entrar" o "Enviar código", la app muestra
  "Conectando..." y no se congela; los botones no se pueden tocar dos veces mientras espera.
- **Sin conexión**: la app muestra "No hay conexión. Revisá internet e intentá de nuevo." y no
  pierde lo que ya se escribió, salvo la contraseña.
- **La sesión vence mientras usa la app**: la próxima acción lo lleva al login con el mensaje
  "Tu sesión venció. Volvé a entrar." Después de entrar, ve la pantalla de inicio.
- **Cambió la contraseña con la sesión abierta en otro celular**: esa otra sesión deja de
  funcionar y pide iniciar sesión de nuevo.
- **Email con mayúsculas o espacios**: el email se compara sin distinguir mayúsculas y
  sin los espacios del principio y del final. La contraseña se compara exacta.
- **El email no llega**: la pantalla del código ofrece pedir uno nuevo y recuerda revisar la
  carpeta de spam. Pedir otro respeta el límite de pedidos por hora.
- **Pide muchos códigos seguidos**: el sistema acepta como máximo 3 pedidos de código por hora;
  después le dice cuánto falta para pedir otro.

## Requirements *(mandatory)*

### Functional Requirements

**Inicio de sesión**

- **FR-001**: El sistema MUST permitir iniciar sesión con email y contraseña.
- **FR-002**: El sistema MUST mostrar el mismo mensaje cuando el email no está registrado y cuando la
  contraseña es incorrecta, para no revelar cuál de los dos falló.
- **FR-003**: Después de 5 intentos fallidos seguidos, el sistema MUST bloquear los intentos
  durante 15 minutos e informar cuánto falta. Un inicio de sesión correcto reinicia el
  conteo.
- **FR-004**: La sesión MUST mantenerse al cerrar y reabrir la app, hasta que el encargado
  cierre sesión o la sesión venza.
- **FR-005**: La sesión MUST vencer después de 30 días sin usar la app. Cada uso renueva el
  plazo de 30 días. Al vencer, la app MUST pedir iniciar sesión de nuevo con
  un mensaje que lo explique.
- **FR-006**: Sin una sesión válida, el sistema MUST rechazar cualquier consulta o cambio de
  datos, salvo iniciar sesión y recuperar la contraseña.

**Cierre de sesión**

- **FR-007**: El encargado MUST poder cerrar sesión desde la app.
- **FR-008**: Al cerrar sesión, esa sesión MUST quedar invalidada en el sistema, no solo en el
  celular.

**Recuperación de contraseña**

- **FR-009**: El encargado MUST poder pedir un código de recuperación desde la pantalla de
  login, escribiendo su email.
- **FR-010**: El sistema MUST enviar el código al email registrado del encargado. El email MUST incluir
  el código, cuánto tarda en vencer y qué hacer si no lo pidió.
- **FR-011**: La respuesta al pedir un código MUST ser la misma esté o no registrado el email.
- **FR-012**: El código MUST vencer a los 15 minutos, MUST servir una sola vez y solo MUST valer
  el último código pedido.
- **FR-013**: Después de 5 intentos fallidos con un mismo código, el sistema MUST anularlo.
- **FR-014**: El sistema MUST aceptar como máximo 3 pedidos de código por hora.
- **FR-015**: Para cambiar la contraseña, el encargado MUST escribir el código y la contraseña
  nueva dos veces.
- **FR-016**: La contraseña nueva MUST tener al menos 8 caracteres.
- **FR-017**: Al cambiar la contraseña, el sistema MUST cerrar todas las sesiones abiertas.

**Seguridad y experiencia**

- **FR-018**: El sistema MUST NOT guardar, registrar ni devolver contraseñas ni códigos de
  recuperación de forma legible.
- **FR-019**: Los mensajes de error MUST estar en español, sin términos técnicos, y MUST decir
  qué hacer.
- **FR-020**: Mientras espera una respuesta del sistema, la app MUST mostrar "Conectando..." y
  MUST impedir enviar el mismo formulario dos veces.
- **FR-021**: El campo de contraseña MUST ocultar lo escrito y MUST permitir mostrarlo con un
  toque.

### Key Entities

- **Encargado**: el único usuario. Tiene un email, que usa para iniciar sesión y para
  recibir el código de recuperación, y una contraseña. Se crea directo en la base de datos.
- **Sesión**: el acceso abierto del encargado en un celular. Tiene fecha de inicio y de
  vencimiento, y puede invalidarse al cerrar sesión o al cambiar la contraseña.
- **Código de recuperación**: un código de un solo uso para fijar una contraseña nueva.
  Tiene vencimiento, cantidad de intentos fallidos, y si ya se usó o fue anulado.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Con la app ya conectada, el encargado inicia sesión en menos de 30 segundos.
- **SC-002**: El encargado recupera la contraseña y vuelve a entrar en menos de 5 minutos desde
  que toca "Olvidé mi contraseña".
- **SC-003**: El 100% de los intentos de ver o cambiar datos sin sesión válida son rechazados.
- **SC-004**: El 100% de los códigos vencidos, usados, reemplazados o anulados son rechazados.
- **SC-005**: Ningún mensaje de error menciona términos técnicos y todos dicen qué hacer.
- **SC-006**: El encargado reabre la app y entra sin escribir la contraseña mientras su sesión
  esté vigente.

## Assumptions

- Hay un solo encargado y se crea directo en la base de datos, con email y
  contraseña.
- Fuera de alcance: registro, varios usuarios, roles y permisos, iniciar sesión con Google
  u otras cuentas externas, y cambiar la contraseña con la sesión iniciada (para eso se usa
  "Olvidé mi contraseña").
- Se usa siempre con conexión a internet (`docs/vision.md`).
- La sesión vence tras 30 días sin uso (ver Clarifications). El plan define cómo se renueva,
  como pide la constitución (principio XI).
- El bloqueo por intentos fallidos es temporal y no permanente, porque hay un solo usuario y
  un bloqueo permanente dejaría la app sin nadie que pueda usarla.
- Cerrar sesión no pide confirmación: se puede deshacer volviendo a iniciar sesión.
- El encargado puede tener la sesión abierta en más de un celular a la vez.
