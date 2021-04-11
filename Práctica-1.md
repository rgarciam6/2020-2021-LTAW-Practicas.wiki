![](https://github.com/rgarciam6/2020-2021-LTAW-Practicas/blob/main/P1/wiki/cabecera%20p1.PNG)
# ÍNDICE DE CONTENIDOS
* [Documentación Técnica](#Servidor)
* [Manual de usuario](#Front-end)

## Documentación Técnica 
### Servidor web
Este servidor web se ha implementado empleando nodejs, este código se encuentra en el archivo ***tienda.js***. El código se estructura de la siguiente manera:
* Se importan los módulos url, http y fs.
* Se declara el puerto 9000 en el que escucha el servidor.
* Se crea el servidor con createServer con una función de retrollamada.
* Se crea el objeto URL y se analiza el recurso solicitado por el cliente, comprobando su extensión para asignarle un tipo de mime. Estos valores son mostrados por consola.
* Se lleva a cabo la lectura asíncrona de los ficheros con fs.readFile(resource, function(err, data), devolviendo 404 Not Found en la cabecera del mensaje si no encuentra la página o 200 OK si se obtiene respuesta, utilizando para ello res.writeHead().
* Con server.listen(PUERTO) se activa el servidor creado para escuchar en el puerto declarado anteriormente.

### Front-end
El front-end de la tienda, en este caso una librería, está formado por una página principal ***tienda.html*** con su correspondiente archivo css para definir el estilo (tienda.css). Dentro de esta página principal encontramos tres productos, tres géneros literarios. Cada uno de estos géneros tiene su propio fichero html y un css común para todos (productos.css)

## Manual de Usuario
### La librería de Rebeca
Para poder adentrarnos en esta librería debemos, en primer lugar, lanzar el servidor de la siguiente manera: 
> node tienda.js  

Una vez lanzado el servidor, abrimos el navegador (preferiblemente **Firefox**) y copiamos la siguiente URL:
> localhost:9000  


#### Bienvenidos a la librería
![](https://github.com/rgarciam6/2020-2021-LTAW-Practicas/blob/main/P1/wiki/pagina_ppal.PNG)

Ahora, para acceder a tu género literario favorito, solo tendrás que hacer click sobre la imagen y cada una de ellas te llevará tres fantásticos libros del género. Para retroceder a la página principal basta con hacer click sobre la cabecera.

En caso de querer comprar alguno de estos libros, al añadir al carrito aparecerá la página de error. Esta página también aparecerá cuando el recurso solicitado no esté disponible.