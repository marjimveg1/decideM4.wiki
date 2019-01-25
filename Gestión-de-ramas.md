Se va a exponer como se realizará la gestión de ramas internamente.

Se creará una rama por cada incidencia  `$ git checkout -b "nombreIncidencia"` , además, si más de una persona está encargado de una misma incidencia se crearan ramas distintas con el nombre de la incidencia más el nombre del usuario encargado de dicha incidencia `$ git checkout -b "nombreIncidencia_nombreUsuario"`. De manera que cuando alguno haya terminado realizará **commit** a su rama y posteriormente **merge** a la rama de la incidencia.

## Comandos básicos para la gestión de ramas
Ver las ramas que hay en un repositorio

 `$ git branch` 

Crear nueva rama y saltar a ella

 `$ git checkout -b "nombre_rama"`

Crear nueva rama 

`$ git branch  "nombre_rama"`

Cambiar de rama

`$ git checkout  "nombre_rama"`

Unir dos ramas

`$ git merge "nombre_rama"`

Ver el estado de la rama en la que nos encontramos (ver si hay conflictos)

`$ git status`


