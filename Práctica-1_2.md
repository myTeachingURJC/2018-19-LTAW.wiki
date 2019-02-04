# Sesión Laboratorio 2: Práctica 1-2

* **Tiempo**: 2h
* **Objetivos de la sesión**: 
  * Aprender a leer ficheros con node
  * Continuar trabajando en la práctica 1

## Contenido 

(TODO)

## Actividades guiadas

Actividades **guiadas** por el profesor. Haremos lo siguiente:

### Ejemplo 1: Lectura de un fichero de texto

Los **ficheros** se leen desde los programas de node.js usando el [módulo fs](https://nodejs.org/api/fs.html)

* Crea un fichero de texto: **test.txt** y guardalo
* Ejecuta este programa en node ([fs_test1.js](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L02-Practica-1/download/fs_test1.js)). Simplemente abre el fichero e imprime en pantalla su contenido

```javascript
var fs = require('fs');

//-- Funcion llamada cuando se ha terminado de leer el fichero
function show_file(err, data) {
    console.log(data)
}
//-- Leer el fichero. Al terminar se invoca a la función show_file
fs.readFile('test.txt', 'utf8', show_file);
```
Esta es la **salida** del programa:

```
$ node fs_test1.js 
En un laboratorio de la URJC, de cucyo nombre no quiero acordarme...
(contenido del fichero de prueba)

$
```

(TODO)

## Actividades NO guiadas

(TODO)

# Autores

* [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
