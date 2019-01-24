En este documento se va a exponer como se va a realizar la gestión de código internamente.

## COMMITS
El mensaje del commit consta de dos partes:
* Subject
* Body

### Subject
El asunto deber ser claro y conciso. No debería contener mas de 50 caracteres. Debe iniciar con una letra mayúscula y no terminar con un punto. Una buena práctica sería escribir el asunto del commit en inglés, pero para mantener una consistencia entre todos los commits del grupo, todo se escribirá en castellano. Si es hace referencia a una incidencia debe ponerse al final entre parentesis el ID de la misma.

### Body
Debemos usar el cuerpo de commit unicamente para el explicar el "Qué" y el "Por qué" del cambio. No deberemos explicar el "Cómo" dentro del cuerpo de un commit.

## PULL REQUEST
Una vez se haya terminado una nueva funcionalidad en una rama de funcionalidad, se tendrá que solicitar un pull request para que dicho cambio sea revisado por un encargado. Dicho pull request tendrá que llevar un formato.

Para crear una plantilla de pull request de nuestro grupo de trabajo se ha hecho uso de las facilidades que da Github para generar este tipo de plantilla. Github permite crear un directorio llamado ".github", en el que añadir nuestras plantillas.
En el caso de los pull request nuestro equipo de trabajo ha añadido un archivo markdown llamado "pull_request_template.md". Con este archivo conseguimos que a la hora de realizar un pull request, GitHub nos muestre la plantilla que nosotros hemos generado en la descripción del pull request.
Algún miembro del grupo debe aceptar dicho pullRequest para confirmar que se puede mergear a la rama mater los nuevos cambios.

(_referencias_: gestión del código de ganimedes-almacenamiento, trabajo que hemos realizado durante la evaluación continua)
