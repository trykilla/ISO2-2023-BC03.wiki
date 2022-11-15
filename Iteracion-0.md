# Equipo

Vamos a establecer a 6 trabajadores, los cuales pueden desempeñar las mismas tareas y todos cobrarán por igual. Además como se dijo en la [Reunión 1](https://github.com/trykilla/ISO2-2023-BC03/wiki/Reuniones#reuni%C3%B3n-1---17-10-2022) se va a subdividir el equipo en 3 grupos de 2 personas: 
* Rubén Crespo y Héctor Alberca 
* Pedro Campos y Dario Andrés Fallavollita
* Raúl Calzado y Adrián Carrasco. 

En la [Reunión 1](https://github.com/trykilla/ISO2-2023-BC03/wiki/Reuniones#reuni%C3%B3n-1---17-10-2022) también se acordó que Hector Alberca será el representante y Pedro Campos el secretario, éste último será el encargado de modificar la wiki.

# Requisitos funcionales

Estos son los requisitos funcionales que se decidieron en la [Reunión 2](https://github.com/trykilla/ISO2-2023-BC03/wiki/Reuniones#reuni%C3%B3n-2---26-10-2022), aquí los presentamos en función de los actores que intervienen en cada requisito:

Todos los usuarios:
* RF1. Login

Servidor:
* RF1. Login
* RF2. Ofrecer servicios de geoposicionamiento
* RF3. Valorar los negocios y hacer recomendaciones
* RF4. Añadir, editar, borrar, mostrar información sobre sus negocios, incluyendo los detalles más importantes
* RF5. Planificar las etapas en función de la disponibilidad de los recursos y tiempos disponibles
* RF6. Mostrar información de los distintos caminos
* RF7. Mostrar el número de peregrinos que están satisfechos (al menos 4 estrellas sobre 5 en sus comentarios) con los diferentes servicios

Dueño de un negocio: 
* RF4. Añadir, editar, borrar, mostrar información sobre sus negocios, incluyendo los detalles más importantes

Usuario administrador:
* RF7. Mostrar el número de peregrinos que están satisfechos (al menos 4 estrellas sobre 5 en sus comentarios) con los diferentes servicios

Usuario cliente:
* RF2. Ofrecer servicios de geoposicionamiento
* RF3. Valorar los negocios y hacer recomendaciones
* RF5. Planificar las etapas en función de la disponibilidad de los recursos y tiempos disponibles
* RF6. Mostrar información de los distintos caminos

En una conversación vía Whatsapp se decidió la prioridad de cada requisito funcional quedando de la siguiente manera:

Prioridad 1:
* RF1. Login

Prioridad 2:
* RF2. Ofrecer servicios de geoposicionamiento
* RF3. Valorar los negocios y hacer recomendaciones

Prioridad 3:
* RF4. Añadir, editar, borrar, mostrar información sobre sus negocios, incluyendo los detalles más importantes

Prioridad 4:
* RF5. Planificar las etapas en función de la disponibilidad de los recursos y tiempos disponibles
* RF6. Mostrar información de los distintos caminos 

Prioridad 5:
* RF7. Mostrar el número de peregrinos que están satisfechos (al menos 4 estrellas sobre 5 en sus comentarios) con los diferentes servicios

# Diagrama de casos de uso y requisitos

## Requisitos
![image](https://user-images.githubusercontent.com/109770731/201770392-281bf13a-a2c5-4cd1-963f-834854f79f7b.png)

## Casos de Uso

![image](https://user-images.githubusercontent.com/109770731/201063107-4d875116-fb93-41ee-8c46-a637b60a4f67.png)

![image](https://user-images.githubusercontent.com/109770731/201063143-9c2da23e-432a-442a-b716-f617a9bdf784.png)

![image](https://user-images.githubusercontent.com/109770731/201063221-9c48a6af-2faa-4447-bda4-52c94ea825ed.png)

![image](https://user-images.githubusercontent.com/109770731/201063284-16d37e87-7d92-4749-91f7-26084c397caa.png)

![image](https://user-images.githubusercontent.com/109770731/201063350-9ad952a1-01ee-4bc7-9cc1-6e32daa5e403.png)

![image](https://user-images.githubusercontent.com/109770731/201063408-bfce5931-09cd-49c9-8945-3b98f8e88462.png)

![image](https://user-images.githubusercontent.com/109770731/201063460-2375a79a-5058-49bd-ad3b-4af5024036a5.png)

# Planificación temporal y estimación del proyecto

Dueño de un negocio

| Req  | CDU   | Definición       | Prioridad | Requis | Anal | Dis | Imp | Pruebas |
|:------:|:-------:|:------------------:|:-----------:|:--------:|:------:|:-----:|:-----:|:---------:|
| RF:1 | CDU:1 |       Login      |     1     |    1   |   1  |  1  |  3 |    5    |
| RF:4 | CDU:4 | Info de Negocios |     3     |    3   |   2  |  5  |  8 |    6   |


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
| RF:4 | CDU:4 | Info de Negocios           |     3     |    6   |   7  |  14  |  18 |    18   |
| RF:5 | CDU:5 |      Planificar etapas     |     4     |    6   |   5  |  10  |  18 |    11   |
| RF:6 | CDU:6 | Informacion de los caminos |     4     |    5   |   8  |  12 |  15 |    6    |
| RF:7 | CDU:7 |    Peregrinos Satisfechos  |     5     |    2   |   13  |  23 |  20 |    3    |

* Planificación ->

![image](https://user-images.githubusercontent.com/109770731/201519911-900261b9-6fb7-4185-8853-7aad0f4e93cc.png)
![image](https://user-images.githubusercontent.com/109770731/201519925-34e4890e-640e-442c-b95b-e2852756d965.png)
![image](https://user-images.githubusercontent.com/109770731/201519936-31a11f79-eba4-49a8-ab5c-6cd4a77d7536.png)
![image](https://user-images.githubusercontent.com/109770731/201519950-3182bf90-af04-43ce-8155-dd749e66227a.png)
![image](https://user-images.githubusercontent.com/109770731/201519977-0509d97b-2fcb-4e97-9f29-c65ed888cfae.png)

![image](https://user-images.githubusercontent.com/109770731/201519993-94eca26e-88cf-426e-84ff-69e2ac7cc661.png)

* Calendario ->
![image](https://user-images.githubusercontent.com/109770731/201519999-b3babd74-30e5-4161-bceb-4cd7bb6101a9.png)
![image](https://user-images.githubusercontent.com/109770731/201520010-1c7969e0-4682-4147-8e1d-96adfa1ca49d.png)

* Llevando a cabo una planificación unificada de desarrollo, con una estimación de los tiempos
necesarios para cada requisito funcional. Teniendo en cuenta que son 3 equipos de trabajadores 
(2 personas en cada equipo) y cada uno de estos equipos trabaja 8 horas diarias. Cobrando cada equipo 20 euros la hora.
En nuestro equipo de trabajo también se trabaja en festivos.
Todas las personas pueden trabajar en todos los ámbitos, solapando iteraciones.
Empezando el día 14 de noviembre y con una iteración final de una duración de 3 días. 
Finalmente, nuestro software quedará definido el día 14 de diciembre, con un esfuerzo total de 412 horas.
Por lo tanto, si tenemos 412 horas a repartir entre los 3 equipos. El precio será un total de 412*20, 8240€
  

