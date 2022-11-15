La primera iteración que corresponde con el RF1 que es el "Login"

## 1. REQUISITOS

Hecho por Pedro y Dario (14 de Noviembre)

La descripción de este requisito es que para que un usuario pueda hacer uso de la aplicación debe validar sus credenciales primero. Hemos identificado 3 actores: el peregrino, el dueño de un negocio y el administrador. Todos los actores tendrán la opción de:

* Registrarse en caso de que no lo estén
* Validar sus credenciales

## 2. ANALISIS.

Hecho por Rubén Crespo y Héctor Alberca (15 de noviembre) 

Para el diagrama de análisis implementamos tres tipos de clases con sus estereotipos:
* Boundary: La UI del cliente y la del Servidor. 
* Control: Ambos controles del cliente y servidor, con las funciones de los casos de uso.
* Entity: El DAO.