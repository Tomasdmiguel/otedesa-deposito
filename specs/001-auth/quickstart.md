# Guía de validación: Autenticación del encargado

Cómo comprobar que la feature cumple la spec. Los detalles de cada ruta están en
[contracts/auth-api.md](contracts/auth-api.md) y los de las tablas en
[data-model.md](data-model.md).

## Requisitos previos

- Node 24 LTS y npm.
- Un proyecto en Neon con dos ramas: `main` (desarrollo) y `test` (tests).
- Una cuenta gratis de Brevo con el remitente verificado y una API key.
- Expo Go o un emulador de Android para probar la app.
- `api/.env` y `app/.env` creados a partir de sus `.env.example`, con datos ficticios.

## Preparación

```bash
npm install
npm run migrate -w api                 # crea las tablas en DATABASE_URL
npm run migrate:test -w api            # crea las tablas en DATABASE_URL_TEST
npm run crear-encargado -w api         # pide email y contraseña; usar datos ficticios
npm run dev -w api                     # API en http://localhost:3000
npm run start -w app                   # app en Expo
```

## Validación automática (criterios de negocio)

```bash
npm run typecheck                      # TypeScript estricto en app, api y contracts
npm run test -w api                    # usa DATABASE_URL_TEST (rama test de Neon)
```

Los tests de la API tienen que cubrir, como mínimo:

| Spec | Qué se verifica |
|---|---|
| US1 1-4, FR-001, FR-002 | Login correcto devuelve token; email no registrado y contraseña incorrecta devuelven el mismo `401`; campos vacíos devuelven `400`. |
| US1 8, FR-003 | El 6.º intento después de 5 fallidos devuelve `429` con `reintentarEnSegundos`; a los 15 minutos (reloj inyectado) vuelve a aceptar. |
| US1 5-6, FR-004, FR-005 | Con uso a los 29 días la sesión sigue; sin uso durante 30 días, `401`. |
| FR-006, principio XI | `GET /auth/sesion` y `POST /auth/logout` sin token devuelven `401`. |
| US3, FR-008 | Después del logout, el mismo token devuelve `401`. |
| US2 1, FR-009 a FR-011 | El pedido devuelve el mismo `202` con email registrado y sin registrar; el email falso recibe el código. |
| US2 2-3, FR-017 | Con el código correcto cambia la contraseña; la anterior falla; todas las sesiones previas devuelven `401`. |
| US2 4-7, FR-012, FR-013 | Código vencido, usado, reemplazado y anulado (tras 5 fallos) son rechazados. |
| US2 8, FR-015, FR-016 | Confirmación distinta o contraseña de menos de 8 caracteres devuelven `400` y no cambian nada. |
| FR-014 | El 4.º pedido en una hora devuelve `429`. |
| FR-018 | La base no contiene contraseñas, tokens ni códigos legibles. |

## Validación manual (criterios de interfaz)

Con la app en un Android, revisar contra la spec y la constitución:

1. **Login**: entrar con los datos correctos lleva a inicio. Con datos incorrectos aparece el
   mensaje de la spec. La contraseña se oculta y se puede mostrar con un toque (FR-021).
2. **Sesión**: cerrar y reabrir la app entra directo a inicio.
3. **Cerrar sesión**: vuelve al login y, al reabrir la app, sigue pidiendo los datos.
4. **Recuperar**: pedir el código, recibir el email de Brevo (revisar spam), escribir el código
   y la contraseña nueva, y entrar con ella.
5. **API dormida**: con la API recién despertando en Render, el botón muestra "Conectando...",
   la app no se congela y no se puede tocar dos veces (FR-020).
6. **Sin conexión**: con el modo avión, aparece "No hay conexión. Revisá internet e intentá de
   nuevo." y el email escrito no se pierde.
7. **Tamaños**: todo lo que se toca mide al menos 48 dp y el texto al menos 16 pt (principio III).
