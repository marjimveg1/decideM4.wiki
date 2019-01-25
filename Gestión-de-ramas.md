Se va a exponer como se realizará la gestión de ramas internamente.

Debido a que es poco tiempo el que hay para realizar el Milestone se ha decidido crear una rama por cada miembro del equipo, esto se realizada a traves del siguiente comando en git  `$ git checkout -b "miembroDelEquipo"`. De manera que cuando alguno haya terminado realizará **commit** a su rama y posteriormente **merge** a la rama master.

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


