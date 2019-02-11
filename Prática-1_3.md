# Sesión Laboratorio 3: Práctica 1-3

* **Tiempo**: 2h
* **Objetivos de la sesión**: 
  * Continuar trabajando en la práctica 1. El servidor debería terminarse esta semana

## Contenido 

* (TODO)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Analizando la URL: Módulo URL

Partimos del ejemplo que vimos en la sesión pasada. Cuando nuestro servidor recibe una **petición**, se nos pasa la **URL solicitada**

```javascript
var http = require('http');

console.log("Arrancando servidor...")

//-- Configurar y lanzar el servidor. Por cada peticion recibida
//-- se imprime un mensaje en la consola
http.createServer((req, res) => {
  console.log("---> Peticion recibida")
  console.log("Recurso solicitado (URL): " + req.url)
}).listen(8080);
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
