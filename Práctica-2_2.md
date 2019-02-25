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
  * [Cargando plantilla desde fichero](#cargando-plantilla-desde-fichero)
  * [Configurando el directorio de las plantillas](#configurando-el-directorio-de-plantillas)
  * [Función render: simplificando todo](#funci%C3%B3n-render-simplificando-todo)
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

```python
from django.http import HttpResponse
from django.template import Template, Context

def index(request):
    fp = open('/home/profes/obijuan/templates/main.html')
    t = Template(fp.read())
    fp.close()
    c = Context({'user': 'Obijuan'})
    html = t.render(c)
    return HttpResponse(html)

#-- Resto del fichero....
```

En este ejemplo, el fichero **main.html** está en la ruta: '/home/profes/obijuan/templates/', y es el siguiente:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Mi tienda</title>
  </head>
  <body>

    <p>Página índice de mi tienda</p>
    <p>Bienvenido {{user}}</p>

  </body>
</html>
``` 

**Lanzamos** el servidor (en el puerto 8080, por ejemplo)

```
python manage.py runserver 8080
```

Y al conectarnos a la URL: **http://127.0.0.1:8080/main** nos aparecerá la página del fichero main.html:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L05-Practica-2/djando-01.png)

### Configurando el directorio de plantillas

En vez de usar la ruta completa, es mejor establecer un **directorio** donde **almacenar todas las plantillas**. Creamos un directorio llamado **templates** dentro **mi_tienda/mi_tienda**. Editamos el archivo **settings.py** y poner ahí la ruta de las plantillas. En este ejemplo, la ruta a mis plantillas es:

```
/home/profes/obijuan/github/2018-19-LTAW-practicas/Practica-2/mi_tienda/mi_tienda/templates/
```

En el fichero **settings.py** editamos el campo **DIRS** que está dentro de **TEMPLATES**, y ponemos la ruta:

```python
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': ['/home/profes/obijuan/github/2018-19-LTAW-practicas/Practica-2/mi_tienda/mi_tienda/templates'],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```
Y ahora modificamos nuestra **función index()** en **views.py** añadiendo la **get_template()** para leer la plantilla. No hace falta especificar la ruta completa, sólo el nombre del fichero. En nuestro caso **main.html**

```python
from django.http import HttpResponse
from django.template.loader import get_template
from django.template import Template, Context

def index(request):
    t = get_template('main.html')
    c = {'user': 'Obijuan'}
    html = t.render(c)
    return HttpResponse(html)

#-- Resto del fichero views.py
```
El código queda mucho **más compacto** y **sencillo**

### Función render: simplificando todo

Todavía se puede **simplificar más** usando la **función render()**. Internamente realiza lo que hemos hecho en los ejemplos anteriores. La nueva **función index()** para gestionar la **página principal** quedaría así:

```python
from django.http import HttpResponse
from django.template import Template, Context
from django.shortcuts import render

def index(request):
    return render(request, 'main.html', {'user':'Obijuan'})

#-- Resto del fichero views.py
```

**¡Sólo una línea!**. A render() le pasamos como parámetros el **mensaje de solicitud** (request), el **nombre de la plantilla** y el **diccionario** con las palabras a sustituir en la plantilla

(TODO)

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

