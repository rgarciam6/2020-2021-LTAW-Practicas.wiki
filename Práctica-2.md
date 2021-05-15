# ÍNDICE DE CONTENIDOS
* [Documentación Técnica](#Servidor)
* [Manual de usuario](#Front-end)

## Documentación Técnica 
### Servidor web
Este servidor web se ha implementado empleando nodejs, este código se encuentra en el archivo ***tienda.js***. El código se estructura de la siguiente manera:
* Se importan los módulos url, http y fs.
* Se declara el puerto 9000 en el que escucha el servidor.
* Se declaran las constantes de la página principal, página de error, formularios de login y pedido, páginas relativas al login, páginas relativas al pedido, páginas relativas al carrito, páginas de los productos y bases de datos json.
* Se han declarado funciones para procesar las cookies del usuario y del carrito y para obtener el total de productos añadidos al carrito.
* Mediante un switch case se procesa la petición en función del recurso solicitado por el usuario.
Se ha realizado la implementación de un servidor web utilizando nodejs, el cual implementará nuevas características en nuestra tienda. Será capaz de procesar una base de datos .json en la cual esta registrada toda la información relativa a la tienda (productos, stock, precios, ofertas, usuarios registrados, pedido realizados,...), tramite de registro, carrito de la compra, tramite de pedidos y la posibilidad de realizar búsquedas.

El código utilizado para ello se estructura de la siguiente forma:

Importación de los módulos http y fs.
Definición del puerto a utilizar, en este caso el puerto 9000 (Indicado en las especificaciones)
Declaración de constantes (Tipos de MIME, páginas HTML de cada sección/producto, formularios, base de datos json, ...)
Obtención de listas variables con los datos de clientes registrados y productos disponibles en la tienda.
Función para procesar una cookie correspondiente al usuario, utilizada para el proceso de Login.
Función para procesar una cookie correspondiente al carrito, la cual contendrá la información de los distintos artículos que se quieren comprar al seleccionar la opción "añadir al carrito".
Función para obtener la lista de artículos añadidos al carrito, procesando la cookie correspondiente.
Creación del servidor:
8.1. Procesamiento de la url.
8.2. Dependiendo del pathname, se obtiene el recurso solicitado para su posterior procesamiento.
8.3. Declaración de un "switch...case" en el cual se declaran los distintos procesamientos correspondientes a cada posible recurso.
Se definen callbacks para que el servidor responda ante la solicitud y tratamiento de datos y para el evento "end".
Por último, se activa el servidor para que escuche en el puerto 9000.