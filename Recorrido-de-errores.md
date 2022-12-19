## Errores en la planificación

En este apartado vamos a comentar los problemas y errores que hemos ido teniendo a lo largo de la práctica, en este caso, le toca a la planificación.

- Nuestro primer error ha sido intentar realizar cuatro aplicaciones como una. Al principio no teníamos muy claro el tema de los puzzles y sus componentes. Tras una reunión con el cliente (Ismael) nos dimos cuenta de que la planificación general era errónea y procedimos a repensar todo de nuevo. Tras largas horas extras en fin de semana (que se pagarán como es debido) llegamos a la conclusión de que debíamos dividir el proyecto en 4 aplicaciones, sean estas: Cliente, Dueño de negocio, Dueño de Pilgrimfy y un único servidor, en el que incluiremos soporte para todos los clientes. 

  Para solucionar estos problemas iniciales, tuvimos que reorganizar la forma de trabajar, que se explica en la página "Explicación Aplicaciones". Tuvimos que eliminar un requisito para reorganizarnos y acabar el proyecto a tiempo.

- El segundo error que hemos cometido viene ocasionado por la fecha de creación de los diagramas. En la clase del día 24 de Noviembre Ismael dijo que para seguir bien la planificación había que crear los diagramas el día en que se empezaba a trabajar en una tarea, pero nosotros lo hacíamos en el día en que había que entregar esa tarea. Eso está mal hecho y a partir de ahora se deben crear los diagramas en la fecha en que se empieza a trabajar en una tarea.

## Error en commit análisis iteración 5

En este caso, se trata de un lapsus que se produjo al hacer el commit de la fase de análisis de la iteración 5, el comentario adjunto decía que la fase terminada era la de diseño, cuando debía decir que era el análisis. Esto provoca que haya dos commits que indican que se ha finalizado la fase de diseño, aunque el primero de ellos se refiere a la de análisis.

## Error en la estandarización

Hemos tenido ciertos errores a la hora de subir y modificar archivos en los commit ya que cada pareja lo subía de una manera hasta que nos dimos cuenta. Esto fue un error puntual y ha sido corregido.

## Día de retraso

La versión beta sale con un día de retraso por problemas con la gestión en el equipo. No influye en el desarrollo porque estaba planeado para que hubiera tiempo de sobra.

## Confusión agente y clases DAO

En las iteraciones que van de la 3 a la 6, se produjo esta confusión. Se dijo que aparece el agente, cuándo realmente es una clase DAO la que debe aparecer, para recuperar los datos de ese objeto concreto de la base de datos. La clase Agente sirve para la conexión general con la base de datos, se debe desarrollar una vez y reutilizarse en el resto de componentes.