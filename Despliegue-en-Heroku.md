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

