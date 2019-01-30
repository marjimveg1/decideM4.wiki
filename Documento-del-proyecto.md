## INFORMACIÓN DEL GRUPO
### Grupo: 1
### Id: 130
### Miembros:
*  [Jiménez Vega María](https://github.com/marjimveg1): 5
* [García Gallego Julia](https://github.com/julgargal): 5

### Enlace de interés:
*  [Repositorio de código](https://github.com/marjimveg1/decideM4)
*  [Sistema desplegado en Heroku](https://decidejulmar5.herokuapp.com/visualizer/sobreNosotros/)

## ÍNDICE
**1.** RESUMEN

**2.** INTRODUCCIÓN Y CONTEXTO

**3.** DESCRIPCIÓN DEL SISTEMA

**4.** PLANIFICACIÓN DEL PROYECTO

**5.** ENTORNO DE DESARROLLO

**6.** GESTIÓN DE INCIDENCIAS

**7.** GESTIÓN DE LA DEPURACIÓN

**8.** GESTIÓN DEL CÓDIGO FUENTE

**9.** GESTIÓN DE LA CONSTRUCCIÓN E INTREGRACIÓN CONTINUA

**10.** GESTIÓN DE LAS LIBERACIONES, DESPLIEGUE Y ENTREGAS

**11.** MAPA DE HERRAMIENTAS

**12.** EJERCICIO DE PROPUESTA DE CAMBIO

**13.** CONCLUSIÓN Y TRABAJO FUTURO


## 1.RESUMEN
En este documento se van a exponer como hemos implementado el subsistema de visualización, todos los aspectos sobre los que ha trabajado el equipo, así como información básica necesaria y algún manual para ayudar a entenderlos.

## 2.INTRODUCCIÓN Y CONTEXTO
Nos encontramos ante un proyecto para la asignatura de Evolución y Gestión de la configuración en el que se propone realizar cambios al sistema de voto electrónico [DECIDE](https://github.com/wadobo/decide). 

El sistema consta de varios [subsistemas](https://github.com/wadobo/decide/blob/master/doc/subsistemas.md) los cuales puedes ser desarrollados de forma aislada cada uno o integrándose.

En primer lugar hay que:
1. Realizar un fork del repositorio de decide (https://github.com/EGCETSII/decide) y clonarlo. 
1.  Configurar el archivo "local_settings.py" donde se configura las rutas de las apps.
2. Instalar dependencias. Estando en la carpeta raíz del proyecto ejecutar:

	` pip3 install -r requirements.txt`

3. Dentro del directorio decide para realizar las migraciones ejecutar (una de las dos opciones):

   ` ./manage.py migrate`
    `python3 manage.py migrate`
4. Para crear super usuario ejecutar(uno de las dos opciones) e introducir los datos que nos piden:

    `./manage.py createsuperuser`
    `python3 manage.py createsuperuser`
5. Por último ejecutamos el servidor:

    `./manage.py runserver`
    `python3 manage.py runserver`



## 3.DESCRIPCION DEL SISTEMA
En este proyecto se va a implementar una interfaz de visualización de resultados única y original partiendo del proyecto base Decide de wadobo. Este proyecto es un gran reto debido a que contamos con menos de una semana para implementar las funcionalidades acordadas, además de implementar pruebas, automatizarlas, desplegar y automatizar dicho despliegue. 

Hemos decidido este subsistema porque para que una aplicación sea llamativa al usuario es primordial que cuente con una interfaz de usuario fácil, intuitiva, accesible y original, que la diferencie de cualquier otra aplicación similar.

### Mejoras que se van a implementar
* Interfaz de usuario del subsistema
    * Página principal
    * Visualizar todos los resultados
    * Visualizar un resultado
    * Filtrar resultados
## 4. PLANIFICACIÓN DEL PROYECTO
Para la planificación del proyecto hemos utilizado la issues donde se han decrito cada una de las tareas que hemos tenido que realizar. Además todos los commits relacionados con dichas issues se encuentran en la descripción de esta misma para que así pudiésemos ir viendo su evolución y revisándole el trabajo a la compañera para poder llegar a cerrar la issue por haber completado la tarea. Desde el primer momento teníamos una planificación concreta que hemos ido llevando a cabo progresivamente. 

En primer lugar teníamos que realizar la implementación del subsistema, incluyendo aquí la Implementación de la visualización del menú principal de las votaciones, [issue #3](https://github.com/marjimveg1/decideM4/issues/3) issue #3, la implementación listar los resultados de todas las votaciones, [issue #4](https://github.com/marjimveg1/decideM4/issues/4), implementación mostrar una votación, [issue #5](https://github.com/marjimveg1/decideM4/issues/5), implementar bootstrap, [issue #6](https://github.com/marjimveg1/decideM4/issues/6), implementar dashboard, [issue #7](https://github.com/marjimveg1/decideM4/issues/7), y calcular estadísticas en un método único, [issue #10](https://github.com/marjimveg1/decideM4/issues/10).

Después, para así llegar a utilizar todas las herramientas vistas en esta asignatura realizamos la implementación de Travis CI, [issue #9](https://github.com/marjimveg1/decideM4/issues/9). Para sacarle el máximo partido a dicha funcionalidad hemos creado test unitarios del sistema, [issue #12](https://github.com/marjimveg1/decideM4/issues/12), los cuales podremos comprobar a través de Travis CI.

También hemos realizado el despliegue en Heroku, [issue #11](https://github.com/marjimveg1/decideM4/issues/11), y por último hemos automatizado el despliegue en Heroku y release. 


## 5.ENTORNO DE DESARROLLO
Como sistema operativo el equipo ha usado Ubuntu 18.04.1 LTS. En ella se han instalado las distintas herramientas necesarias:
*   Python3  
`sudo apt install python3 `

*  Pycharm v2018.3.3 como IDE
      1. Descargar el paquete de https://www.jetbrains.com/pycharm/download/#section=windows
      2. Descomprimirlo
      3. A través de la consola de comandos acceder hasta la carpeta bin del archivo descomprimido
      4. Ejecutar `./pycharm.sh`
*  PostgreSQL, para instalarla seguir los pasos de las presentaciones proporcionadas por la asignatura.

      1.`sudo su - postgres`

      2.`psql -c "createuserdecide with password'decide'"psql-c "`

      3.`create database decide owner decide"`
*  Git (https://git-scm.com/book/es/v1/Empezando-Instalando-Git)
      1. `sudo apt-get update`
      2. `sudo apt-get install git`
      3. Crear cuenta en o en si ya tenemos acceder
            * git config --global user.name "user_name"
            * git config --global user.email email@domain.com      

## 6. GESTIÓN DE INCIDENCIAS
[Enlace a la gestión de incidencias](https://github.com/marjimveg1/decideM4/wiki/Gesti%C3%B3n-de-incidencias)


## 7. GESTIÓN DE LA DEPURACIÓN
## 8. GESTIÓN DEL CÓDIGO FUENTE
[Enlace a la gestión de código](https://github.com/marjimveg1/decideM4/wiki/Gesti%C3%B3n-de-c%C3%B3digo)
## 9. GESTIÓN DE LA CONSTRUCCIÓN E INTREGRACIÓN CONTINUA
Debido a que este proyecto ha sido propuesto y desarrollado únicamente para el Milestone 4, nos hemos tenido que organizar para que diese tiempo a implementar todas las funcionalidades en el plazo de 6 días, es decir, este proyecto solo se constituye de una construcción aunque dentro de ella haya existido la integración continua. 

Para gestionar dicha construcción, como hemos puntualizado anteriormente, disponemos de varias ramas en las que trabajamos, cada uno de los integrantes de este proyecto cuenta con su rama personal, la cual es dennominada con el nombre de usuario del integrante, en la que va trabajando y desarrollando las diferentes funcionalidades que tiene que realizar. Después, y tras comprobar a través de Tavis CI que el cambio realizado en la rama es correcto y sin errores, se subiría a la rama máster haciendo en ésta "merge" de cualquiera de las ramas de los integrantes.

Para gestionar la integración continua hemos implementado Travis CI, añadiendo en nuestro proyecto el fichero .travis.yml y siguiendo las instrucciones ofrecidas en la práctica 5 de la asignatura. 
 
`language: python `

`python: `
`- "3.6"`

`services:`
`- postgresql`

`env: `
`- DJANGO=2.0 DB=postgres`

`global:`
`- PGPORT=5432`

`install: `
`- pip3 install -r requirements.txt`

`before_script:`
`- cd decide`
`- psql -c "create user decide with password 'decide'"`
`- psql -c "create database decide owner decide"`
`- python3 manage.py makemigrations`
`- python3 manage.py migrate`

`script: `
`- python3 manage.py test `

`addons:`
`postgresql: '9.6'`
## 10. GESTIÓN DE LAS LIBERACIONES, DESPLIEGUE Y ENTREGAS

## 11.  MAPA DE HERRAMIENTAS
* Framework --> [Django](https://www.djangoproject.com/)
* IDE --> [PyCharm 2018.3](https://www.jetbrains.com/pycharm/)
* Gestión de incidencias --> Github  (https://github.com/marjimveg1/decideM4/issues)
* Gestión de equipos --> Github (https://github.com/marjimveg1/decideM4/projects/1)
* Gestión de código --> Github 
* Gestión de despliegue --> Heroku
* Gestión de la integración continua --> [TravisCI](https://travis-ci.com) 


## 12. EJERCICIO DE PROPUESTA DE CAMBIO

## 13. CONCLUSIÓN Y TRABAJO FUTURO



