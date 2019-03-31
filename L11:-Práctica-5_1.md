![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L11-Practica-5/Portada/Portada.png)

# Sesión Laboratorio 11: Práctica 5-1

* **Tiempo**: 2h
* **Fecha**: Lunes, 08-Abril-2019
* **Objetivos de la sesión**: 
  * TODO

## Contenido 

* [Enunciado práctica 5](#enunciado-pr%C3%A1ctica-5)
* [Actividades guiadas](#actividades-guiadas)
  * [Instalando electron](#instalando-electron)
  * [Arrancando electron](#arrancando-electron)
  * [Programa javascript de prueba, en el navegador](#programa-javascript-de-prueba-en-el-navegador)
  * [El evento Ready](#el-evento-ready)
  * [Creando la ventana principal](#creando-la-ventana-principal)
* TODO
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Enunciado Práctica 5

TODO

* Convertir el cliente del chat de la práctica 4 en una aplicación ejecutable con electron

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

(TODO)

### Programa javascript de prueba, en el navegador





TODO
### Convirtiéndolo en una aplicación independiente, con electron

TODO

### Distribuyendo la aplicación, en Linux

TODO

## Actividades NO guiadas

TODO

# Autores

* [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
