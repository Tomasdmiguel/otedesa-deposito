# Visión: app de depósito para Otedesa

## Problema

Otedesa registra en papel todo lo que entra y sale de su depósito.
No se sabe con claridad qué stock hay disponible, se puede anotar
cualquier número, es fácil confundirse y los papeles se pierden.
Tampoco se sabe quién recibió los materiales, cuántos materiales se
usaron en cada obra ni cuánto costaría comprarlos hoy. Si falta
algo, no hay forma de saber qué pasó.

## Usuario

El encargado de Otedesa, que administra el stock desde el celular.

## La v1 incluye

- Login con usuario y contraseña, y recuperar contraseña.
- Crear obras y cerrarlas: una obra cerrada no acepta más retiros.
- Ingresar materiales al depósito con su cantidad y precio.
- Retirar materiales para una obra, indicando quién los recibió.
- No permitir retirar más de lo disponible.
- Ver el stock general: lo ingresado, lo retirado y lo disponible.
- Ver el resumen de una obra: los materiales que recibió y su costo,
  calculado con el último precio de compra.

## La v1 no incluye

- Registro de usuarios: el usuario se crea directo en la base de datos.
- Varios depósitos.
- Otras empresas además de Otedesa.
- Varios usuarios con distintos permisos.
- Pasar materiales de una obra a otra.
- Cargar facturas con una foto.
- Reportes en Excel o PDF.

## Supuestos

- Se usa siempre con conexión a internet.
- Hay un solo depósito común: el material no pertenece a una obra
  hasta que se retira.

## Preguntas abiertas

- ¿Cambia el costo de una obra cerrada si después entra un precio nuevo?
