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

## Pasos a seguir para subir a la rama máster el código
Con ayuda de los comandos básicos expuestos en el punto anterior vamos a proceder a mostrar el orden de los pasos a seguir desde que se escribe el código hasta que éste es guardado en la rama máster.




