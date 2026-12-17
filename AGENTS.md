# AGENTS.md

App de depósito para Otedesa. Monorepo: `app/` (Expo + React Native),
`api/` (Express), `docs/`. Trabajamos con Spec-Driven Development (SDD),
en modo spec-anchored: la spec es la fuente de verdad y el código la sigue.

## Antes de empezar cualquier tarea

1. Leé `MEMORY.md`.
2. Leé la constitución: `.specify/memory/constitution.md`.
3. Si la tarea es de una feature, leé su spec, plan y tareas en `specs/<feature>/`.

## Flujo SDD

1. Constitución → 2. Spec → 3. Clarificación → 4. Plan → 5. Tareas
   → 6. Implementación → 7. Validación.

- No pases al paso siguiente sin que yo apruebe el artefacto actual.
- La spec no menciona tecnología. La tecnología va en el plan.
- El plan respeta la constitución. Si alguna regla no se puede cumplir,
  frená y explicá por qué antes de seguir.

## Durante la implementación

- Hacé solo lo que dicen las tareas. Si algo no está en la spec, no lo agregues:
  proponelo y esperá respuesta.
- Implementá una tarea por vez y marcala como hecha solo cuando sus tests pasen.
- Si encontrás un caso que la spec no cubre, frená: primero se agrega a la spec,
  después al código.
- Si el código no cumple la spec, se corrige el código. La spec solo cambia
  cuando cambia el requisito, y la cambio yo.

## Validación (paso 7)

- Cada criterio de aceptación tiene al menos un test de la API y todos pasan.
- Revisá que no haya código que no salga de ninguna tarea.
- Resumime qué se hizo y qué quedó pendiente.

## Cuándo preguntar

Preguntame antes de: agregar dependencias, cambiar la estructura del repo,
borrar archivos, tocar la base de datos de producción o cambiar una spec.

## Al terminar cada sesión

Actualizá `MEMORY.md` siguiendo sus reglas.
