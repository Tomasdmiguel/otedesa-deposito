# AGENTS.md

App de depósito para Otedesa. Monorepo: `app/` (Expo + React Native),
`api/` (Express), `contracts/` (esquemas Zod compartidos), `docs/`. Trabajamos con Spec-Driven Development (SDD),
en modo spec-anchored: la spec es la fuente de verdad y el código la sigue.

## Antes de empezar cualquier tarea

1. Leé `MEMORY.md`.
2. Leé la constitución: `.specify/memory/constitution.md`.
3. Si la tarea es de una feature, leé su spec, plan y tareas en `specs/<feature>/`.
4. Si la tarea tiene interfaz, leé `docs/diseno.md` y usá sus tokens: nada de colores ni
   tamaños sueltos. Para crear o revisar el diseño, usá el subagente `disenador`.

## Flujo SDD

1. Constitución → 2. Spec → 3. Clarificación → 4. Plan → 5. Tareas
   → 6. Implementación → 7. Validación.

Comandos de Spec Kit: `/speckit-constitution`, `/speckit-specify`, `/speckit-clarify`,
`/speckit-plan`, `/speckit-tasks`, `/speckit-analyze` (antes de implementar),
`/speckit-implement` y `/speckit-converge` (en la validación).

- No pases al paso siguiente sin que yo apruebe el artefacto actual.
- La spec no menciona tecnología. La tecnología va en el plan.
- El plan respeta la constitución. Si alguna regla no se puede cumplir,
  frená y explicá por qué antes de seguir.

## Durante la implementación

- Hacé solo lo que dicen las tareas. Si algo no está en la spec, no lo agregues:
  proponelo y esperá respuesta.
- Implementá una tarea por vez. Marcala como hecha solo cuando cumpla sus criterios:
  tests de la API en verde y, si tiene criterios de interfaz, la checklist marcada por mí.
- Si encontrás un caso que la spec no cubre, frená: primero se agrega a la spec,
  después al código.
- Si el código no cumple la spec, se corrige el código. La spec solo cambia
  cuando cambia el requisito, y la cambio yo.

## Validación (paso 7)

- Cada criterio de negocio tiene al menos un test de la API y todos pasan.
- Cada criterio de interfaz tiene un ítem en una checklist que yo marco probando la app
  en el celular. Pasame la checklist y esperá a que la marque.
- Revisá que no haya código que no salga de ninguna tarea.
- Resumime qué se hizo y qué quedó pendiente.

## Cuándo preguntar

Preguntame antes de: agregar dependencias, cambiar la estructura del repo,
borrar archivos, tocar la base de datos de producción o cambiar una spec.

## Al terminar cada sesión

Actualizá `MEMORY.md` siguiendo sus reglas.
