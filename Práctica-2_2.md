![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L04-Practica-2/Portada/Portada.png)

# Sesión Laboratorio 5: Práctica 2-2

* **Tiempo**: 2h
* **Fecha**: Lunes, 25-Febrero-2019
* **Objetivos de la sesión**: 
  * Manejar plantillas en ficheros externos
  * Usar la base de datos
  * Continuar con la práctica 2

## Contenido 

* [Actividades guiadas](#actividades-guiadas)
* TODO 
* [Actividades NO guiadas](https://github.com/myTeachingURJC/2018-19-LTAW/wiki/Pr%C3%A1ctica-1_1#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Actividades guiadas

Actividades **guiadas** por el profesor. Haremos lo siguiente:

### Cargando plantilla desde fichero

Partimos del último ejemplo de la sesión anterior. Añadimos una URL nueva que será el punto de entrada de la página principal: **main/**. El fichero **urls.py** es:

```python
from django.conf.urls import include, url
from django.contrib import admin
from mi_tienda.views import mi_funcion
from mi_tienda.views import mi_producto
from mi_tienda.views import saludo
from mi_tienda.views import index

urlpatterns = [
    url(r'^main/', index),
    url(r'^producto/(\d{1,2})/', mi_producto ),
    url(r'^saludo/', saludo),
    url(r'^hola/', mi_funcion),
    url(r'^test/', include(admin.site.urls)),
]
```

En el fichero de las vistas, **views.py**, añadimos la **función index** que lee la página principal del fichero **main.html**





## Actividades NO guiadas

* Continúa trabajando en tu tienda

# Autores

* [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)

