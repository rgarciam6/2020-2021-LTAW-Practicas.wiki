![](https://github.com/rgarciam6/2020-2021-LTAW-Practicas/blob/main/P2/cabecera_wiki.PNG)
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
* Con server.listen(PUERTO) se activa el servidor creado para escuchar en el puerto declarado anteriormente.

### Front-end
El front-end de la tienda, en este caso una librería, está formado por una página principal ***tienda.html*** con su correspondiente archivo css para definir el estilo (tienda.css). Dentro de esta página principal encontramos tres productos, tres géneros literarios. Cada uno de estos géneros tiene su propio fichero html y un css común para todos (productos.css). 
Al acceder a la página principal tenemos la opción de registrarnos y de buscar el libro que nos interese. Tan solo se puede realizar la compra si se está registrado. No aparecerá la opción de Ir al carrito hasta que no nos registremos. Una vez registrados podremos llenar la cesta con todos los libros que queramos.

### Mejora
Se actualiza el stock de los productos tras realizar una compra.

## Manual de usuario
### La librería de Rebeca
Para poder adentrarnos en esta librería debemos, en primer lugar, lanzar el servidor de la siguiente manera: 
> node tienda.js  

Una vez lanzado el servidor, abrimos el navegador (preferiblemente **Firefox**) y copiamos la siguiente URL:
> localhost:9000  


#### Bienvenidos a la librería
![](https://github.com/rgarciam6/2020-2021-LTAW-Practicas/blob/main/P2/pagina_ppal.PNG)

Ahora, para acceder a tu género literario favorito, solo tendrás que hacer click sobre la imagen.  
Podrás volver a la página principal haciendo click sobre el enlace de Acceso a la pagina principal.  
Para poder comprar tus libros favoritos debes registrarte en primer lugar.  
Una vez registrado te saldrá la opción de ir al carrito para poder ver los artículos incluidos y finalizar tu compra.  
Si aún no estás registrado saldrá una página indicando que no estás registrado y si intentas acceder a cualquier recurso no disponible aparecerá una página de error.