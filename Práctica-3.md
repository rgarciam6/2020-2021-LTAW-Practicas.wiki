![](https://github.com/rgarciam6/2020-2021-LTAW-Practicas/blob/main/P3/public/cabecera_wiki.PNG)
# ÍNDICE DE CONTENIDOS
* [Documentación Técnica](# Documentación Técnica)
* [Manual de usuario](# Manual de usuario)

## Documentación Técnica 
Esta práctica esta formada por un servidor ***chat-server.js***, un cliente ***chat-client.js***, el archivo html ***chat.html*** y el archivo css ***chat.css***. Los archivos chat-client.js, chat.html, chat.css y las imágenes están dentro de la carpeta public.

### Back end  
#### Servidor
* Se cargan las dependencias que vamos a utilizar (socket.io, http, express, colors)
* Se declara el puerto en el que escucha el servidor (8080)
* Se declaran las variables de los mensajes de respuesta del servidor y el contador de usuarios.
* Se crea el servidor de websockets
* Se definen los puertos de entrada a la aplicación web
* Si hay una nueva conexión se suma uno al contador de usuarios y se envía mensaje de bienvenida al usuario que accede y un mensaje global al resto de usuarios conectados informando de que hay un nuevo usuario
* Si un usuario se desconecta se resta uno al contador de usuarios.
* Se analiza el mensaje recibido y si empieza por '/' se envía un mensaje de respuesta únicamente a ese usuario con el comando especial que haya introducido: 
** /help: Mostrará una lista con todos los comandos soportados
** /list: Devolverá el número de usuarios conectados
** /hello: El servidor nos devolverá el saludo
** /date: Nos devolverá la fecha
** Si no se introduce ninguno de estos comandos se enviará el mensaje "Comando no reconocido"
* Si el mensaje no empieza por '/' se enviará al resto de usuarios del chat

#### Cliente
* Se obtienen los elementos de la interfaz
* Se declara la variable sonido con el audio que sonará cada vez que llegue un mensaje
* Se crea un websocket
* Recibe el mensaje, lo muestra y suena el sonido
* Al apretar el botón se envía mensaje al servidor
* Se borra el mensaje actual del apartado para escribir los mensajes

#### Mejora
Se incluye sonido de Messenger cada vez que llega un mensaje.

### Front end
Está formado por el archivo chat.html y chat.css, que define el estilo del html.
El html está formado por la cabecera *head* en la que se define el formato de texto, la compatibilidad con diferentes dispositivos, la hoja de estilo (chat.css), la fuente utilizada para el chat, el título, se carga la biblioteca socket.io y el fichero javascript del cliente (chat-client.js). En el cuerpo está incluido la caja de texto para escribir los mensajes y el display que muestra los mensajes recibidos.
## Manual de usuario
¡Bienvenido al chat!
Para empezar a chatear lo primero que debes hacer es instalar en tu equipo los siguientes paquetes:
> npm i websocket  
> npm i socket.io  
> npm i express  
> npm i colors  

Tras esta instalación debes abrir un terminal y ejecutar el comando:
> node chat-server.js  
 
Y abrir un navegador (***Firefox***) y copiar la siguiente URL:
> localhost:8080  

Así ya podrás acceder al chat
![](https://github.com/rgarciam6/2020-2021-LTAW-Practicas/blob/main/P3/public/chat.PNG)