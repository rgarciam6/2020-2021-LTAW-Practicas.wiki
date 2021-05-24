![](https://github.com/rgarciam6/2020-2021-LTAW-Practicas/blob/main/P3/public/cabecera_wiki.PNG)
# ÍNDICE DE CONTENIDOS
* [Documentación Técnica](#Documentación-Técnica)
* [Manual de usuario](#Manual-de-usuario)

## Documentación Técnica 
Esta práctica está formada por ***main.js*** que es el servidor, ***index.js*** que es el archivo que se encarga de gestionar la interfaz gráfica de la aplicación, ***index.html*** que es el archivo html de la interfaz gráfica y ***index.css*** para dar estilo a la interfaz gráfica. En la carpeta public están los archivos relativos al cliente del chat (js, html y css y las imágenes y sonidos empleados). En los ficheros ***package.json*** y ***package-lock.json*** se encuentran las dependencias del programa.

### main.js
Basado en el fichero chat-server.js de la P3, en el que se añade el siguiente código:
* Se cargan más dependencias necesarias (electron, ip y process)
* Se crea una variable para la creación de la ventana principal
* Se crea el punto de entrada que ejecuta la función ready cuando electron está listo
* Se crea la ventana principal y se permite que ésta tenga acceso al sistema
* Se carga la interfaz gráfica en html (fichero index.html)
* Se obtienen los elementos de la interfaz (versión de node, versión de electron, version de chrome, arquitectura, plataforma, directorio, ip y el archivo chat.html para mostrar la url en la interfaz gráfica)
* Se envía esta información al proceso de renderizado para que lo muestre por la interfaz gráfica
* Con electron.ipcMain.handle se reciben los mensajes del renderizador.

### index.js
* Se carga el módulo electron
* Se obtienen los valores enviados por el proceso principal mediante el comando ipc.Renderer.on()
* Con ipcRenderer.invoke() se envía un mensaje al proceso principal cada vez que se pulse el botón de mensajes de prueba

### index.html
Está formado por la cabecera head en la que se define el formato de texto, la compatibilidad con diferentes dispositivos, la hoja de estilo (index.css), el título, códigos de seguridad y el fichero javascript index.js. En el cuerpo está incluida la información del sistema, los usuarios conectados, la URL, el botón para enviar mensajes de prueba y el display para visualizar los mensajes recibidos.

### Mejora
Se muestra más información del sistema

## Manual de usuario
¡Bienvenido al chat!
Para empezar a chatear lo primero que debes hacer es instalar en tu equipo los siguientes paquetes:
> npm i websocket  
> npm i socket.io  
> npm i express  
> npm i colors
> npm i electron  
> npm i ip  
> npm i process
  
Tras esta instalación debes abrir un terminal y ejecutar el comando que lanzará la aplicación:
> npm start 
![](https://github.com/rgarciam6/2020-2021-LTAW-Practicas/blob/main/P4/interfaz1.PNG)
![](https://github.com/rgarciam6/2020-2021-LTAW-Practicas/blob/main/P4/interfaz2.PNG)

Y abrir un navegador (***Firefox***) y copiar la siguiente URL:
> localhost:8080/chat.html  

Así ya podrás acceder al chat
![](https://github.com/rgarciam6/2020-2021-LTAW-Practicas/blob/main/P3/public/chat.PNG)