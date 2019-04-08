![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/Portada/Portada.png)

# Sesión Laboratorio 11: Práctica 5-1

* **Tiempo**: 2h
* **Fecha**: Lunes, 08-Abril-2019
* **Objetivos de la sesión**: 
  * Enunciado de la práctica 5
  * Aprender a hacer nuestra primera aplicación con electron

## Contenido 

* [Enunciado práctica 5](#enunciado-pr%C3%A1ctica-5)
* [Actividades guiadas](#actividades-guiadas)
  * [Instalando electron](#instalando-electron)
  * [Arrancando electron](#arrancando-electron)
  * [Programa javascript de prueba, en el navegador](#programa-javascript-de-prueba-en-el-navegador)
  * [El evento Ready](#el-evento-ready)
  * [Creando la ventana principal](#creando-la-ventana-principal)
  * [Definiendo la interfaz en html](#definiendo-la-interfaz-en-html)
  * [Dando estilo](#dando-estilo)
  * [Javascript de control de la interfaz gráfica](#javascript-de-control-de-la-interfaz-gr%C3%A1fica)
  * [Distribuyendo la aplicación](#distribuyendo-la-aplicaci%C3%B3n)
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Enunciado Práctica 5

Converir el **cliente del chat** de la **práctica 4** en una **aplicación nativa ejecutable**, con **electron**.  Por un lado se deberá **lanzar el servidor**, al que se podrán conectar clientes web como en la práctica 4. En esta práctica añadimos un cliente nuevo: el **nativo**, que tendrá la misma apariencia que en la práctica 4, pero que **NO** se lanzará desde el navegador

## Actividades guiadas

Actividades **guiadas** por el profesor. Comenzaremos por hacer un ejemplo "hola mundo" en el **navegador**, en javascript, que luego convertiremos a una **aplicación ejecutable** usando **electron**

### Instalando electron

Empezamos nuestro proyecto. Lo primero será **instalar electron**. Es muy fácil: es un paquete que se instala con **npm**. Creamos un directorio nuevo donde hacer el proyecto de prueba, entramos en él y **ejecutamos** este comando en el **terminal**:

```
npm install electron
```

Esto es lo que aparece en el **terminal**. No nos preocupamos por los warnings que aparecen:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/electron-01.png)

En el **directorio** de nuestro proyecto nos aparecerán dos elementos: el directorio **node_modules** y el fichero **package-lock.json**

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/electron-02.png)

### Arrancando electron

Nuestro primer **hola mundo** simplemente sacará un **mensaje por la consola**. Lo usaremos para comprobar que electron se ha instalado bien y que todo está funcionando

Creamos el fichero **package.json** con el siguiente contenido:

```json
{
  "name": "mi-electron-app",
  "version": "0.1.0",
  "main": "main.js",
  "scripts": {
    "start": "electron ."
  }
}
```

Ahora que ya sabemos más, nos damos cuenta de que el package.json está en formato JSON, que ya conocemos. Se está declarando un **objeto** con cuatro **propiedades**: name, version, main y scripts. Esta última propiedad es a su vez otro **objeto**, con la propiedad **start**

Nuestro programa se almacenará en el fichero **main.js**, que de momento sólo tendrá lo siguiente:

```javascript
const electron = require('electron')

console.log("Arrancando electron...")
```

Se importa el **módulo electron** y se imprime una traza en la consola. Para probarlo hay que **ejecutar** el siguiente **comando**:

```
npm start
```

En el **terminal** veremos esto:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/electron-03.png)

El programa **no termina**, sino que el control lo toma electron y se queda esperando a que ocurran eventos. Para terminarlo hay que pulsar **ctrl-c**

### El evento ready

La aplicación principal de electron la controlamos con el objeto electron.app. Lo primero que hacemos es capturar el evento "ready". Nos indica que está todo inicializado y listo para ejecutar nuestro código. Como siempre, de momento colocamos sólo una traza para ver lo que está pasando. El código de **main.js** es ahora:

```javascript
const electron = require('electron')

console.log("Arrancando electron...")

//-- Punto de entrada. En cuanto electron está listo,
//-- ejecuta esta función
electron.app.on('ready', ()=>{
  console.log("Evento Ready!")
})
```

Lo **ejecutamos**:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/electron-04.png)

Efectivamente vemos la traza de Ready. **¡Nuestro código ya tiene el control!**

### Creando la ventana principal

La **ventana principal** de nuestra aplicación se crea llamando al método **electron.BrowserWindow()**, al que se le pasa como **parámetro** un **objeto** donde se definen las **propiedades de la ventana**. Nosotros le pasaremos los atributos **width** y **height** para establecer el **tamaño a 600x200**

```js
const electron = require('electron')

console.log("Arrancando electron...")

//-- Punto de entrada. En cuanto electron está listo,
//-- ejecuta esta función
electron.app.on('ready', ()=>{
  console.log("Evento Ready!")

  // Crear la ventana principal de nuestra Interfaz Gráfica
  win = new electron.BrowserWindow({
    width: 600,
    height: 400
  })
})
```

La **ventana** que se nos crea está en **blanco**, porque todavía **no hemos añadido nada**. Nos aparecerá en su parte superior el **menú por defecto**, que tiene las opciones de **File**, **Edit**, **View**, **Window** y **Help**

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/electron-05.png)

Nuestra aplicación todavía no hace nada pero... **¡Hemos creado nuestra primera aplicación gráfica multiplataforma!**

En esta **animación** se muestra en **funcionamiento**:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/electron-06.gif)

Este **menú** por defecto lo podemos **eliminar** invocando a **setMenuBarVisibility(false)**. El código sería el siguiente:

```js
const electron = require('electron')

console.log("Arrancando electron...")

//-- Punto de entrada. En cuanto electron está listo,
//-- ejecuta esta función
electron.app.on('ready', ()=>{
  console.log("Evento Ready!")

  // Crear la ventana principal de nuestra Interfaz Gráfica
  win = new electron.BrowserWindow({
    width: 600,
    height: 400
  })

  //-- En la parte superior se nos ha creado el menu
  //-- por defecto
  //-- Si lo queremos quitar, hay que añadir esta línea
  win.setMenuBarVisibility(false)
})
```

No obstante, como ahora estamos aprendiendo, **es mejor dejarlo**. En el **menú Help** encontraremos los enlaces a la documentación de electron y también necesitaremos el acceso a las **herramientas del desarrollador** (developers tools), en el **menú View**

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/electron-07.png)

### Definiendo la interfaz en HTML

Ahora ya podemos definir la **interfaz** de nuestra app en **HTML**, igual que se hace en las páginas web. En el fichero index.html creamos este página:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>TEST!</title>
  </head>
  <body>
    <h3>MI PRIMERA APP EN ELECTRON!!!</h3>
    <button type="button" id="button">Click</button>
    <p id="display"></p>
  </body>
</html>  
```

Utilizamos el método **loadFile()** para cargar el **index.html** y que se renderice en nuestra ventana

```js
const electron = require('electron')

console.log("Arrancando electron...")

//-- Punto de entrada. En cuanto electron está listo,
//-- ejecuta esta función
electron.app.on('ready', ()=>{
  console.log("Evento Ready!")

  // Crear la ventana principal de nuestra Interfaz Gráfica
  win = new electron.BrowserWindow({
    width: 600,
    height: 400
  })

  //-- En la parte superior se nos ha creado el menu
  //-- por defecto
  //-- Si lo queremos quitar, hay que añadir esta línea
  //win.setMenuBarVisibility(false)

  //-- Cargar la interfaz gráfica, que se encuentra en el
  //-- fichero index.html
  win.loadFile('index.html')
})
```

Al **ejecutarlo**, la **ventana** que aparece tiene esta pinta:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/electron-08.png)

Si apretamos el **botón** no sucede nada todavía, porque no lo hemos programado

### Dando estilo

El **estilo** se lo damos igual que en cualquier página html: usando una **hoja de estilo** en css. Creamos el fichero **mycss.css**:

```css
h3 {
  margin: auto;
  width: 93%;
  padding: 20px;
  background-color: lightgreen;
  border-radius: 10px;
}

#display {
    border: 2px solid lightblue;
    padding: 10px;
}
```

Modificamos el **index.html** para leer esta **hoja de estilo**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>TEST!</title>
    <link rel="stylesheet" href="mycss.css">
  </head>
  <body">
    <h3>MI PRIMERA APP EN ELECTRON!!!</h3>
    <br>
    <button type="button" id="button">Click</button>
    <p id="display"> </p>
  </body>
</html>
```

Y la **aplicación** ahora se ve así:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/electron-09.png)

### Javascript de control de la interfaz gráfica

Escribiremos **código javascript** para implementar la funcionalidad del botón, que simplemente **imprimirá** una cadena en el **párrafo** inferior cada vez que se apriete. Lo guardamos en el fichero **app.js**:

```js
function main()
{
  console.log("Estoy en app.js...")

  //-- Obtener los elementos del interfaz, del DOM
  let button = document.getElementById('button')
  let display = document.getElementById('display')

  //-- Cuando se aprieta el botón...
  button.onclick = () => {

    //-- Sacar un mensaje en la consola
    console.log("click!")

    //-- Añadir la cadena al párrafo
    display.innerHTML += "holi "
  }
}
```

Modificamos el fichero **index.html** para que se **cargue** el **fichero app.js** y se invoque a la **función main** cuando se termine de visualizar la **página** en la ventana principal

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>TEST!</title>
    <link rel="stylesheet" href="mycss.css">
    <script src="app.js"></script>
  </head>
  <body onload="main();">
    <h3>MI PRIMERA APP EN ELECTRON!!!</h3>
    <br>
    <button type="button" id="button">Click</button>
    <p id="display"> </p>
  </body>
</html>
```

Una vez arrancada la aplicación, cada vez que se **apriete el botón** veremos aparecer una nueva **cadena** en el **párrafo interior**, así como una **traza en la consola**. Todas las llamadas a **console.log()** desde app.js se visualizarán en la consola de la ventana principal (que es en realidad un navegador)

También veremos en la consola unos **warning de seguridad**. De momento no nos preocupamos por ellos

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/electron-10.png)

En esta **animación** se muestra en funcionamiento. También se **abre la consola** para ver las trazas que aparecen al apretar el botón

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/electron-11.gif)

**¡Ya tenemos nuestra primera app en electron funcionando!**

### Distribuyendo la aplicación

Para **distribuir** nuestra aplicación, y que se pueda ejecutar en otros ordenadores directamente, hay que bajarse primero los [ejecutables de electron](https://github.com/electron/electron/releases)

Para el caso de **Linux**, nos bajamos este fichero: [electron-v4.1.3-linux-x64.zip](electron-v4.1.3-linux-x64.zip) y lo descomprimimos y entramos en la carpeta

Dentro de **resources** creamos la carpeta **app** y ahí colocamos todos nuestros **ficheros fuente**

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/electron-12.png)

En la **carpeta principal** renombramos el ejecutable **electron** al nombre que queramos, por ejemplo **mi_app**, y lo lanzamos

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/electron-13.gif)

## Actividades NO guiadas

* Empezar con la práctica 5
* Ahora el **cliente nativo** es otra aplicación en node. Para comunicarte con los **websockets** con el servidor tendrás que instalar el **paquete socket.io-client**

```
npm install socket.io-client
```
* Para que el cliente **establezca la conexión con el servidor** necesitarás estas dos líneas:

```js
const io = require('socket.io-client');
const socket = io('http://localhost:3000');
```

# Autores

* [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
