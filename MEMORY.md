# MEMORY.md

## Reglas de esta memoria

- Máximo 50 líneas en total, contando estas reglas.
- Se actualiza al final de cada sesión.
- Antes de agregar, si se pasaría de 50 líneas, borrá lo que ya no sirve:
  pendientes resueltos, estados viejos, decisiones que ya están en la
  constitución o en una spec.
- No copies lo que ya está en la constitución, las specs o el plan: anotá
  solo dónde está.
- Si algo de acá contradice una spec o la constitución, manda la spec o la
  constitución. Corregí la memoria.

## Estado actual

- Hecho: visión (`docs/vision.md`) y constitución v2.0.0.
- 001-auth: spec, plan y `tasks.md` (58 tareas). `/speckit-analyze` corrido y corregido
  (sin críticos).
- Siguiente: implementar con `/speckit-implement`, una tarea por vez.

## Decisiones de 001-auth

- Lo que hoy usa solo `auth` vive en `auth`; pasa a `shared/` cuando lo use otra feature
  (lectura estricta del principio VII). La infraestructura de la API (db, errores, validar) sí
  va en `shared/`: la usan `app.ts` y `server.ts`.
- Textos exactos de errores: en el contrato (`specs/001-auth/contracts/auth-api.md`), no en la spec.

## Decisiones (con su porqué)

- Stock por material en un depósito común: lo que importa es cuánto hay,
  no de qué factura salió.
- Costo de las obras con el último precio de compra: es lo que costaría
  reponerlo hoy.
- React Native con Expo: el usuario se maneja mejor con una app que con una web.
- Express aparte: aprender backend para ser Full Stack.
- Render gratis + "Conectando...": un solo usuario, no hace falta más infraestructura.

## Aprendizajes (errores que no hay que repetir)

- (vacío)

## Pendientes y preguntas abiertas

- ¿Cambia el costo de una obra cerrada si después entra un precio nuevo?
- Spec de retiros: fijar el máximo de toques (salió de la constitución porque con
  la confirmación no daba en 3).
- Cantidades enteras (bolsas, unidades). Cada presentación es un material con su
  propio stock (cemento 25 kg ≠ cemento 50 kg): va en la spec de materiales/ingresos.
- Backups: ¿cifrados como artifact o guardados en otro lado gratis?
