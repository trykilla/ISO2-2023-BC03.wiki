# Equipo

Vamos a establecer a 6 trabajadores, los cuales pueden desempeñar las mismas tareas y todos cobrarán por igual. Además como se dijo en la Reunión 1 se va a subdividir el equipo en 3 grupos de 2 personas: 
* Rubén Crespo y Héctor Alberca 
* Pedro Campos y Dario Andrés Fallavollita
* Raúl Calzado y Adrián Carrasco. 

Y como se decidió en la Reunión 1 Hector Alberca será el representante y Pedro Campos el secretario, éste último será el encargado de modificar la wiki.

# Requisitos funcionales

Como se decidió en la Reunión 2 los requisitos funcionales que hemos seleccionado son:

- Login
- Servicios de geoposicionamiento (usar la ubicación para ofrecer el servicio más cercano)
- Los peregrinos podrán valorar los negocios y hacer recomendaciones
- Los dueños de los negocios podrán añadir, editar, borrar, mostrar información sobre sus negocios, incluyendo los detalles más importantes
- Los peregrinos podrán planificar las etapas en función de la disponibilidad de los recursos y tiempos disponibles
- Mostrar información de los distintos caminos
- Se mostrará el número de peregrinos que están satisfechos (al menos 4 estrellas sobre 5 en sus comentarios) con los diferentes servicios

# Planificación temporal y estimación del proyecto

Dueño de un negocio

| Req  | CDU   | Definición       | Prioridad | Requis | Anal | Dis | Imp | Pruebas |
|:------:|:-------:|:------------------:|:-----------:|:--------:|:------:|:-----:|:-----:|:---------:|
| RF:1 | CDU:1 |       Login      |     1     |    1   |   1  |  1  |  3 |    5    |
| RF:4 | CDU:4 | Info de Negocios |     3     |    3   |   2  |  5  |  12 |    6   |


Usuario -> Administrador
| Req  | CDU   | Definición       | Prioridad | Requis | Anal | Dis | Imp | Pruebas |
|:------:|:-------:|:------------------:|:-----------:|:--------:|:------:|:-----:|:-----:|:---------:|
| RF:1 | CDU:1 |       Login      |     1     |    1   |   4  |  3  |  2 |    5    |
| RF:7 | CDU:7 | Peregrinos Satisfechos |  5  |    1   |   6  |  10  |  10 |    1   |


Servidor 

|  Req |  CDU  |         Definición         | Prioridad | Requis | Anal | Dis | Imp | Pruebas |
|:----:|:-----:|:--------------------------:|:---------:|:------:|:----:|:---:|:---:|:-------:|
| RF:1 | CDU:1 |            Login           |     1     |    1   |   1  |  3  |  7  |    4    |
| RF:2 | CDU:2 |       Geoposicionamiento   |     2     |    4   |   7  |  8 |  14 |    10    |
| RF:3 | CDU:3 |        Valoraciones        |     2     |    1   |   6  |  6  |  15 |    3    |
| RF:4 | CDU:4 | Info de Negocios           |     3     |    3   |   5  |  9  |  10 |    12   |
| RF:5 | CDU:5 |      Planificar etapas     |     4     |    4   |   2  |  5  |  9 |    7   |
| RF:6 | CDU:6 | Informacion de los caminos |     4     |    2   |   6  |  7 |  9 |    2    |
| RF:7 | CDU:7 |    Peregrinos Satisfechos  |     5     |    1   |   7  |  13 |  10 |    2    |

Usuario - > Cliente
|  Req |  CDU  |         Definición         | Prioridad | Requis | Anal | Dis | Imp | Pruebas |
|:----:|:-----:|:--------------------------:|:---------:|:------:|:----:|:---:|:---:|:-------:|
| RF:1 | CDU:1 |            Login           |     1     |    1   |   1  |  3  |  7  |    4    |
| RF:2 | CDU:2 |       Geoposicionamiento   |     2     |    2   |   4  |  4 |  10 |    7    |
| RF:3 | CDU:3 |        Valoraciones        |     2     |    2   |   4  |  6  |  7 |    3    |
| RF:5 | CDU:5 |      Planificar etapas     |     4     |    2   |   3  |  5  |  9 |    4    |
| RF:6 | CDU:6 | Informacion de los caminos |     4     |    3   |   2  |  5  |  6 |    4    |

Suma total
|  Req |  CDU  |         Definición         | Prioridad | Requis | Anal | Dis | Imp | Pruebas |
|:----:|:-----:|:--------------------------:|:---------:|:------:|:----:|:---:|:---:|:-------:|
| RF:1 | CDU:1 |            Login           |     1     |    6   |   6  |  13  |  23  |    18    |
| RF:2 | CDU:2 |       Geoposicionamiento   |     2     |    6   |   11  |  12 |  24 |    17    |
| RF:3 | CDU:3 |        Valoraciones        |     2     |    3   |   10  |  15  |  22 |    6    |
| RF:4 | CDU:4 | Info de Negocios           |     3     |    6   |   7  |  14  |  22 |    18   |
| RF:5 | CDU:5 |      Planificar etapas     |     4     |    6   |   5  |  10  |  18 |    11   |
| RF:6 | CDU:6 | Informacion de los caminos |     4     |    5   |   8  |  12 |  15 |    6    |
| RF:7 | CDU:7 |    Peregrinos Satisfechos  |     5     |    2   |   13  |  23 |  20 |    3    |



LLevando a cabo una planificación unificada de desarrollo, con una estimación de los tiempos
necesarios para cada requisito funcional. Teniendo en cuenta que son 3 equipos de trabajadores 
(2 personas en cada equipo) y cada uno de estos equipos trabaja 8 horas diarias. Cobrando cada equipo 20 euros la hora.
En nuestro equipo de trabajo también se trabaja en festivos.
Todas las personas pueden trabajar en todos los ámbitos y las tareas se pueden repartir pero no solapar iteraciones.
Empezando el día 14 de noviembre y con una iteración final de una duración de 3 días. 
Finalmente, nuestro software quedará definido el día 14 de diciembre, con un esfuerzo total de 416 horas.
Por lo tanto, si tenemos 416 horas a repartir entre los 3 equipos. El precio será un total de 416*20, 8320€