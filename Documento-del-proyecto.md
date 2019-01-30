## DECIDE-GANÍMEDES-VISUALIZACIÓN(2)
### Grupo: 1
### Id: 130
### Miembros:
* [García Gallego Julia](https://github.com/julgargal): 5
*  [Jiménez Vega María](https://github.com/marjimveg1): 5

### Enlace de interés:
*  [Repositorio de código](https://github.com/marjimveg1/decideM4)
*  [Sistema desplegado en Heroku](https://decidejulmar5.herokuapp.com/visualizer/sobreNosotros/)
*  Url a opera: http://opera.eii.us.es/egc/public/grupo/ver/id/130
*  [Presentación](https://github.com/marjimveg1/decideM4/blob/master/doc/Milestone%204.pdf)


***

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


***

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
Debido a que en nuestro subsistema la mayoría del coódigo ha sido de interfaz, esta parte se ha ido depurando de manera que a la vez que se cambiaba en el IDE el código se recargaba la página y podían verse los resultados.

Sin embargo, para el cálculo de las estadísticas hemos implementado un método en el que se calculan todos los datos necesarios. Esto en un principio estaba en el propio método que redirecciona al template, sin embargo, nos dimos cuenta que los métodos de calculo daban fallos y era complicado encontrar donde se producían dichos fallos. En este momento necesitamos la gestión de depuración.

Creamos una issue #10 en la que se propuse crear un método en el que se calculasen los datos y el cual fuese llamado por el método de la vista, esto facilitaría la depuración del método.

Además, en el archivo [tests.py](https://github.com/marjimveg1/decideM4/blob/master/decide/visualizer/tests.py) creamos distintos casos de pruebas, tanto positivos como negativos de manera que nos ayudaba a depurar el código.

## 8. GESTIÓN DEL CÓDIGO FUENTE
[Enlace a la gestión de código](https://github.com/marjimveg1/decideM4/wiki/Gesti%C3%B3n-de-c%C3%B3digo)
## 9. GESTIÓN DE LA CONSTRUCCIÓN E INTREGRACIÓN CONTINUA
Debido a que este proyecto ha sido propuesto y desarrollado únicamente para el Milestone 4, nos hemos tenido que organizar para que diese tiempo a implementar todas las funcionalidades en el plazo de 6 días, es decir, este proyecto solo se constituye de una construcción aunque dentro de ella haya existido la integración continua. 

Para gestionar dicha construcción, como hemos puntualizado anteriormente, disponemos de varias ramas en las que trabajamos, cada uno de los integrantes de este proyecto cuenta con su rama personal, la cual es dennominada con el nombre de usuario del integrante, en la que va trabajando y desarrollando las diferentes funcionalidades que tiene que realizar. Después, y tras comprobar a través de Tavis CI que el cambio realizado en la rama es correcto y sin errores, se subiría a la rama máster haciendo en ésta "merge" de cualquiera de las ramas de los integrantes.

Para gestionar la integración continua hemos implementado Travis CI, añadiendo en nuestro proyecto el fichero [.travis.yml](https://github.com/marjimveg1/decideM4/blob/master/.travis.yml) y siguiendo las instrucciones ofrecidas en la [práctica 5] (https://1984.lsi.us.es/wiki-egc/index.php/Integraci%C3%B3n_continua_(con_Python)) de la asignatura.


## 10. GESTIÓN DE LAS LIBERACIONES, DESPLIEGUE Y ENTREGAS
## Pasos a seguir para el despliegue automatizado
Heroku es una empresa que ofrece "Plataformas como servicios" y nos permite despreocuparnos de tareas de mantenimiento de infraestructura (por ejemplo aprovisionamiento y administración de servidores) de las soluciones que ofrecen "Infraestructura como Servicio" (Amazon EC2). 

Ésta será la herramienta que vamos a usar para adaptar nuestra app a un entorno de desarrollo, es decir, desplegar nuestra aplicación. 

Para ello, lo primero que tenemos que hacer será registrarnos en la web de Heroku y crear una nueva app (como se puede ver en la imagen, tenemos 2 app creadas):
![](https://raw.githubusercontent.com/marjimveg1/decideM4/master/Despliegue%20imagenes/Captura%20de%20pantalla%20de%202019-01-29%2017-42-49.png)

Después asociaremos nuestra cuenta de gitHub con la plataforma Heroku y elegiremos la rama que queremos desplegar. Además ya que nuestro proyecto tiene integración continua, elegimos la opción del despliegue automático seleccionando "Wait for CI to pass before deploy" y le damos a "Deploy branch".
![](https://raw.githubusercontent.com/marjimveg1/decideM4/master/Despliegue%20imagenes/Captura%20de%20pantalla%20de%202019-01-29%2017-45-09.png)

Y... listo! Ya tenemos desplegada nuestra aplicación!! 

## Comprobación del despliegue automatizado
Ahora vamos a realizar un pequeño cambio en el titulo de una de las vistas para así comprobar que el despliegue está automatizado y que en el caso de que pase los test de Travis CI, el despliegue de nuestra aplicación se actualizará automáticamente.

Vamos a añadir una "S" en uno de los títulos (en la imagen siguiente podemos ver el cambio). Todas estas pruebas serán realizadas en la rama "desployjulmar" ya que como podemos observar en las imágenes anteriores, es la rama que hemos elegido al implementar el despliegue automatizado en Heroku:
![](https://raw.githubusercontent.com/marjimveg1/decideM4/master/Despliegue%20imagenes/Captura%20de%20pantalla%20de%202019-01-29%2016-58-43.png)

Tras el paso anterior, esperaremos a que Travis CI valide el cambio realizado en nuestra rama "desployjulmar":
![](https://raw.githubusercontent.com/marjimveg1/decideM4/master/Despliegue%20imagenes/Captura%20de%20pantalla%20de%202019-01-29%2017-00-06.png)

Una vez validado el cambio, si nos vamos a Heroku, podremos ver como comienza la actualización del despliegue:
![](https://raw.githubusercontent.com/marjimveg1/decideM4/master/Despliegue%20imagenes/Captura%20de%20pantalla%20de%202019-01-29%2016-59-54.png)

Cuando la actualización anteriormente mencionada finalice, podremos comprobar accediendo a nuestra aplicación como el cambio realizado ha sido aplicado en dicha vista:
![](https://raw.githubusercontent.com/marjimveg1/decideM4/master/Despliegue%20imagenes/Captura%20de%20pantalla%20de%202019-01-29%2017-02-18.png)


## 11.  MAPA DE HERRAMIENTAS
![](https://github.com/marjimveg1/decideM4/blob/master/Despliegue%20imagenes/mapa%20de%20herramientas.JPG)
* Framework --> [Django](https://www.djangoproject.com/)
* IDE --> [PyCharm 2018.3](https://www.jetbrains.com/pycharm/)
* Gestión de incidencias --> Github  (https://github.com/marjimveg1/decideM4/issues)
* Gestión de equipos --> Github (https://github.com/marjimveg1/decideM4/projects/1)
* Gestión de código --> Github 
* Gestión de despliegue --> Heroku
* Gestión de la integración continua --> [TravisCI](https://travis-ci.com) 


## 12. EJERCICIO DE PROPUESTA DE CAMBIO
Este ejercicio esta pensado para que se realice el proceso de cambio. Hemos elegido un cambio real que ha ocurrido durante el transcurso del desarrollo del proyecto.

### Paso1: Crear incidencia
Se debe crear una indicendia (**issue**) y completar los siguiente campos:
* Assignes: Se le asigna al creador, a quien realice el seguimiento y a algún otro miembro si se encargará también de darle solución. En este caso a *marjimveg1 y a *julgargal
* Labels: En este caso se le asigna bug
* Projects: Decide_m4
* Milestone : Milestone 4
![](https://github.com/marjimveg1/decideM4/blob/master/Despliegue%20imagenes/propuesta%20de%20cambio%201.JPG)

### Paso2: Aceptar la incidencia
Para aceptar la incidencia hay que irse al [tablero](https://github.com/marjimveg1/decideM4/projects/1) y la tarjeta que corresponde con la issue creada pasarla de la columna **ToDo** a **InProgress**

![](https://github.com/marjimveg1/decideM4/blob/master/Despliegue%20imagenes/propuesta%20de%20cambio%202.JPG)

### Paso3: Implementar la solución
Para implementar la solución habría que seguir una serie de pasos:

1. Actualizar las ramas
`git pull`

2. Si estamos en la rama master cambiarnos a nuestra rama
`git checkout marjimveg1`

3. Mergea la rama master con nuestra rama
`git merge master`

4. Subir los cambios mergeados
`git push`

5. Repetir los pasos indicados en la issue (en caso de que nos lo hayan asignado y no hayamos visto antes dicho error) y recreamos el error

6. Nos vamos al IDE 
`cd Descargas/pycharm/bin/ ./pycharm.sy`

7. Poner solución al error, en este caso se arregla cambiado al try/ catch, en el catch  `raise Http404` que es lo que lanza el error 404 por  `context = super().get_context_data(**kwargs)` para que muestre la vista de estadísticas sin errores, aunque no muestre datos. 

### Paso4: Comprobar en local
Ya que es un fallo que puede comprobarse en local facilmente se comprueba, suponiendo que no hay datos ya que lo hemos realizado antes.
1. Ejecutamos el servidor `python3 manage.py runserver`

2. Abrimos la url 127.0.0.1/visualizer/estadisticas

3. Comprobamos que no salta error 404

### Paso5: Subir los cambios a nuestra rama
1. Añadimos el archivo para que pueda ser commiteado
`git add "nombreArchivo"`

2. Realizamos commit del cambio en el que le ponemos un nombre y mencionamos la issue a la que corresponde.
`git commit -m "Corregida #13"`

3. Realizamos push de los cambios
`git push`

### Paso6: TravisCI
Ya que travis está automatizado para cada vez que se realiza un cambio en alguna de las ramas se ejecute y realice un build en caso que esté todo correcto. En la propia issue se puede ver como se ha realizado dicho commit y si ha pasado travis o no.

### Paso7: Esperar que sea revisado
Otro miembro del equipo debe revisar el cambio y dar el visto bueno para que sea mergeado a la rama master

### Paso8: Mergear los cambios a la master
Una vez que el miembro del equipo ha dado el visto bueno se llevan los cambios a la master
1. Cambiamos a la rama master
`git checkout master`

2. Actualizamos la rama master
`git pull`

3. Mergeamos los cambios de marjimveg1 a master
`git merge marjimveg1`

4. Realizamos push
`git push`

### Paso9: Como se ha realizado otro push Travis vuelve a ejecutarse creando correctamente el build
![](https://github.com/marjimveg1/decideM4/blob/master/Despliegue%20imagenes/buil%201.JPG)

### Paso10: Cerrar la issue
Cerrar la issue y automaticamente en el table del proyecto se mueve a la columna **Done**

### Paso11: Crear release
En caso de considerarse un cambio importante y que se considere necesario se creará otra release, en la que se seguirá la plantilla de versionado explicado en dicho apartado.

### Paso12: Realizar despliegue
Si se ha realizado otro release se debería realizar otro despliegue siguiendo los pasos que se muestran en el apartado "Gestión de despliegue"


## 13. CONCLUSIÓN Y TRABAJO FUTURO
## Conclusion
Cuando hace 6 días decidimos realizar desde el decide primitivo la implementación del subsistema de visualización ninguna de las dos eramos conscientes de todo lo que íbamos a aprender en esta semana.
Ha sido todo un reto realizar este proyecto en tan poco tiempo, pero estamos muy contentas por la evolución que ha tenido la aplicación y nosotras con ella. 
Aquí, en el Milestone 4, hemos podido demostrar todo lo aprendido durante el curso y la funcionalidad y utilidad que tiene cada una de las herramientas con las que hemos trabajado. 

## Trabajo futuro
Como trabajo futura proponemos:
* La implementación de otra vista la cual nos muestre las estadísticas de los votos realizados por los usuarios de la aplicación, ya que ahora mismo solo obtenemos información de las votaciones realizadas. 


