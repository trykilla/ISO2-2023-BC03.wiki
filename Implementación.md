# Implementación del código.

Para la implementación se ha seguido el esquema de **Maven** propuesto en clase. Decidimos hacer cuatro proyectos, manteniendo el *login* de forma apartada para que pudiera ser reutilizado. Para la *final_release* tuvimos que cambiar ciertas cosas sobre la implementación por confusión a la hora de crear el agente, explicado en la página [Errores](https://github.com/trykilla/ISO2-2023-BC03/wiki/Recorrido-de-errores).

Se divide cada proyecto de aplicación en submódulos, uno para cada iteración, así como un submódulos también para la parte que conectará con el servidor.
El trabajo final queda definido por cinco proyectos (uno por aplicación, sin tener en cuenta el login) con sus respectivos submódulos de iteraciones.
Para mantener la estandarización siempre se han mantenido las mismas clases en todas las aplicaciones. 

El único detalle a destacar es que para reutilizar el login, se ha creado como paquete y añadido este como dependencias en cada uno de los demás proyectos. Así se ha hecho también con el agente que conecta a la base de datos, implementado en la iteración 2 del servidor y reutilizado para todas las demás siguiendo el mismo modelo de empaquetado.