![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L04-Practica-2/Portada/Portada.png)

# Sesión Laboratorio 6: Práctica 2-3

* **Tiempo**: 2h
* **Fecha**: Lunes, 4-Marzo-2019
* **Objetivos de la sesión**: 
  * Crear nuestra "APP" de Django
  * Aprender a meter recursos estáticos: css, js, imágenes
  * Aprender a manejar el modelo de datos, y la base de datos
  * Continuar con la práctica 2

## Contenido 

* [Actividades guiadas](#actividades-guiadas)
  * [Creando "APPs" en Django](#creando-apps-en-django)
  * [Añadiendo nuestra App en settings.py](#a%C3%B1adiendo-nuestra-app-en-settingspy)
  * [Fichero urls.py de nuestra App](#fichero-urlspy-de-nuestra-app)
  * [Fichero views.py de nuestra App](#fichero-viewspy-de-nuestra-app)
  * [Carpeta templates de nuestra app](#carpeta-templates-de-nuestra-app)
  * [Carpeta static con los elementos estáticos](#carpeta-static-con-los-elementos-est%C3%A1ticos)
  * [Añadiendo un fichero Javascript](#a%C3%B1adiendo-un-fichero-javascript)
  * [Modelo de datos](#modelo-de-datos)
    * [Creando la base de datos](#creando-la-base-de-datos)
    * [Introduciendo productos en la base de datos](#introduciendo-productos-en-la-base-de-datos)
    * [Leyendo los productos de la base de datos](#leyendo-los-producto-de-la-base-de-datos)
  * [Vista para mostrar los productos](#vista-para-mostrar-los-productos)
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Actividades guiadas

Actividades **guiadas** por el profesor. Haremos lo siguiente:

### Creando Apps en Django

Un **proyecto web** creado con Django en realidad es la **suma de muchas aplicaciones**. Podemos tener la tienda, un blog, una encuesta... de forma que sean modulares y las podamos integrar fácilmente en otros proyectos. Hasta ahora hemos trabajado con Djando sin tener en cuenta esta modularidad

Vamos a crear un **proyecto nuevo**, desde cero, que llamaremos **mi_proyectoweb**. Nos vamos a la carpeta donde estén nuestros proyectos de prueba y escribimos:

```
django-admin startproject mi_proyectoweb
```
 
Esto ya lo conocemos. Se nos ha creado el directorio **mi_proyectoweb**, y dentro tenemos el fichero **manage.py** y otro directorio que se llama igual: mi_proyectoweb

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-01.png)

La **estructura de directorios** que tenemos hasta ahora es la mostrada en esta imagen:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-02.png)

Ahora creamos nuestra aplicación: la tienda. La llamaremos **mi_tienda**. Para crearla, entramos en el directorio **mi_proyectoweb**, donde se encuentra el fichero **manage.py** y **ejecutamos** el siguiente comando:

```
python manage.py startapp mi_tienda
```

Nos aparecerá una **nueva carpeta**, al mismo nivel que manage.py, llamada **mi_tienda**

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-03.png)

Y esta es la nueva **estructura de los directorios**:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-04.png)

Lanzamos el servidor, como ya sabemos, para comprobar que todo está funcionando bien. **Ejecutamos** el comando:

```
python manage.py runserver
```

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-05.png)

Y desde el **navegador** comprobamos que tenemos acceso a través de la URL: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-06.png)

Veremos también que nos ha aparecido un fichero nuevo: **db.sqlite3**. Es el que contendrá la **base de datos** de nuestra tienda

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-07.png)

### Añadiendo nuestra App en settings.py

Para **integrar la App** en nuestro proyecto hay que añadirla en el fichero **settings.py**, en la lista que pone **INSTALLED_APPS**. Añadimos la cadena **'mi_tienda'** al final

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'mi_tienda',
]
```

### Fichero urls.py de nuestra App

Los **puntos de entrada** (URLS) de nuestra tienda los añadiremos dentro de la propia app, para que sea todo más **modular**. Primero tenemos que **configurar** el fichero **mi_proyectoweb/mi_proyectoweb/urls.py** para indicarle que añada los puntos de entrada que definiremos en la app:

```python
from django.conf.urls import url, include
from django.contrib import admin

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'', include('mi_tienda.urls') ),
]
```

Y ahora creamos el fichero **mi_proyectoweb/mi_tienda/urls.py** con los puntos de entrada. De momento crearemos sólo el **punto de entrada principal** 

```python
from django.conf.urls import url
from . import views

urlpatterns = [
    url(r'^$', views.home_view),
]
```

Cada vez que se acceda a la **página principal**: http://127.0.0.1:8000/  se llamará a la **función home_view()** del fichero **views.py** de nuestra App

### Fichero views.py de nuestra App

Crearemos la **vista** de nuestra **página principal**, que de momento será un "Hola mundo". Editamos el fichero **mi_proyectoweb/mi_tienda/views.py** y añadimos:

```python
# -*- coding: utf-8 -*-
from __future__ import unicode_literals

from django.shortcuts import render
from django.http import HttpResponse

# Create your views here.
def home_view (request):
    html = "Bienvenido a mi tienda!!"
    return HttpResponse(html)
```

**Lanzamos** el servidor y lo probamos. En el **navegador** nos debe aparecer esto:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-08.png)

La **estructura de los directorios** hasta el momento es la siguiente:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-09.png)

### Carpeta templates de nuestra App

**Creamos** la carpeta **templates** dentro de **mi_proyectoweb/mi_tienda** y colocamos este fichero HTML, que llamaremos **index.html**

```htlm
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>MI TIENDA</title>
  </head>
  <body>
    <p>BIENVENIDO A MI TIENDA!!</p>
    <p>Esto es un fichero HTML (template)</p>
  </body>
</html>
```

Ahora modificamos la **vista** (mi_tienda/views.py) para que lea este **fichero html**:

```python
# -*- coding: utf-8 -*-
from __future__ import unicode_literals

from django.shortcuts import render
from django.http import HttpResponse

# Create your views here.
def home_view (request):
    return render(request, "index.html", {})
```

Y en el **navegador** veremos que se ha **renderizado** la nueva página:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-10.png)

Así queda la **estructura de directorios**:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-11.png)

### Carpeta static con los elementos estáticos

Los elementos **estáticos**: estilo, imágenes y ficheros javascripts se almacenan en la carpeta **mi_tienda/static**. Para hacer un prueba creamos un fichero de estilo y lo guardamos en **static/mi-css.css**

```css
body {
  background-color: lightblue;
}
```

Simplemente cambia el fondo a azul claro, para comprobar que funciona. Además, añadimos esta **imagen**: [logo-urjc.png](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/download/logo-urjc.png)

Modificamos el **index.html** para incluir la **imagen** y el **fichero de estilo**

```html
{% load staticfiles %}

<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>MI TIENDA</title>
    <link rel="stylesheet" href="{% static 'mi-css.css'%}">
  </head>
  <body>
    <p>BIENVENIDO A MI TIENDA con estilo</p>
    <img src="/static/logo-urjc.png" alt="NOPE">
  </body>
</html>
```

Observa que hemos añadido el siguiente **comando** para tener acceso a los **archivos estáticos**:

```
{% load staticfiles %}
```

Ahora si recargamos la **página del navegador**, veremos lo siguiente:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-12.png)

La **estructura de directorios** ha quedado así:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-13.png)

### Añadiendo un fichero javascript

Los ficheros **Javascript** son también **recursos estáticos**, así que los situamos en el directorio **static**. Modificaremos el ejemplo anterior para añadir un **botón** que nos permita **mostrar/ocultar el logo**. El HTML es el siguiente:

```html
{% load staticfiles %}

<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>MI TIENDA</title>
    <link rel="stylesheet" href="{% static 'mi-css.css'%}">
     <script src="{% static 'mi-js.js' %}"></script>
  </head>
  <body onload="main();">
    <p>BIENVENIDO A MI TIENDA con estilo y js</p>
    <img src="/static/logo-urjc.png" alt="NOPE" id="logo">
    <br>
    <button type="button" id="boton">Click me</button>
  </body>
</html>
```

Observa que hemos **añadido** la siguiente **línea** en la cabeza, para cargar el fichero **mi-js.js**:

```
<script src="{% static 'mi-js.js' %}"></script>
```

El fichero **javascript** está en **static/mi-js.js**

```javascript
function main()
{
  console.log("Holaaaaaaaaaa")

  var boton = document.getElementById('boton')
  var img = document.getElementById('logo')

  var img_on = true;

  boton.onclick= () => {
    if (img_on) {
      img.style.display="None"
      img_on = false
    }
    else {
      img.style.display = "inline"
      img_on = true
    }
  }
}
```

Al recargar la **página**, nos aparece lo siguiente en el navegador:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-14.png)

Al **apretar el botón** el logo desaparece. Y al volver a pulsarlo **aparece** de nuevo. En esta **animación** lo vemos en acción. En la consola se **imprime** también una cadena, al arrancar el programa

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-15.gif)

### Modelo de datos

En nuestra tienda tendremos **productos**, con sus **nombres**, **descripciones**, **precios**, **descuentos**, etc... es decir, que tenemos que **modelar los datos** que vamos a usar, y que se guardan en una **base de datos** a la que accederán nuestros programas en python

#### Creando la base de datos

Los **datos** los definimos en el fichero **mi_tienda/models.py**. Vamos a hacer un ejemplo en el que trabajaremos con productos con los siguientes datos: **Nombre**, **precio** y el **stock** disponible

Creamos la **clase Product** y dentro de ella definimos estos tres campos, de la siguiente manera:

```python
from __future__ import unicode_literals

from django.db import models

# Create your models here.
class Product (models.Model):
    name = models.CharField(max_length=200)
    stock = models.IntegerField()
    price = models.FloatField()
```

Para crear la estructura de la base de datos, y que se integre en el fichero, ejecutamos el siguiente **comando**:

```
python manage.py makemigrations
```

Luego **ejecutamos** este otro comando:

```
 python manage.py migrate
```
Si todo ha ido bien, en la **consola** nos aparece algo como esto:
```
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, mi_tienda, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying mi_tienda.0001_initial... OK
  Applying sessions.0001_initial... OK
```
#### Introduciendo productos en la base de datos

Para que funcione nuestra tienda tenemos que introducir algunos **artículos de prueba** en la **base de datos**. Lo haremos directamente desde una **consola Python**. Ejecutamos el siguiente **comando**:

```
python manage.py shell
```

Esto nos abre una **consola de python** con todas las **bibliotecas** de django ya accesibles. Lo primero que hacemos es importar nuestra clase Product:

```python
from mi_tienda.models import Product
```

Y ahora introducimos nuestro **primer artículo** invocando al **constructor** de la **clase Product**. En este ejemplo estoy haciendo una tienda de "chips". Uno de ellos es una FPGA, de las que hay 3 en stock y su precio es de 6.3€

```python
In [3]: p1 = Product(name="fpga", stock=3, price=6.3)
Out[4]: <Product: Product object>
```

Esto nos ha creado el objeto p1, que es nuestro artículo. Podemos acceder a su información escribiendo su nombre seguido de un punto y el nombre de los campos creados:

```python
In [5]: p1.name
Out[5]: 'fpga'

In [6]: p1.stock
Out[6]: 3

In [7]: p1.price
Out[7]: 6.3
```

Para **grabar** el artículo en la base de datos ejecutamos el **metodo save()**:

```python
In [8]: p1.save()
```

Introducimos dos artículos más, y los **grabamos**:

```
p2 = Product(name="risc-v", stock=10, price=5.8)
p3 = Product(name="7400", stock=5, price=0.30)
p2.save()
p2.save()
```

Salimos de la consola con el comando **exit()**

#### Leyendo los producto de la base de datos

La **lectura de la base de datos** la podemos hacer desde la propia consola, para comprobar que está todo OK. Luego integraremos el código en nuestra propia vista de Django. **Arrancamos** una consola

```
python manage.py shell
```

* **Cargamos** nuestro modelo de datos:

```
from mi_tienda.models import Product
```

* Para leer todos los productos que tenemos guardados, usamos el siguiente comando:

```python
productos = Product.objects.all()
```

Esto nos devuelve una **lista de objetos**. Al ser una lista, podemos utilizar la **función len()** para saber el número de artículos que tenemos:

```python
In [3]: len(productos)
Out[3]: 3
```
Vamos a ver cuál es el **primer producto**, y su **precio**:

```python
In [4]: productos[0].name
Out[4]: u'fpga'

In [5]: productos[0].price
Out[5]: 6.3
```

### Vista para mostrar los productos

Vamos a crear una **URL nueva** que nos permite **mostrar todos los productos** que hay en la base de datos. La llamaremos **/list**. Primero creamos la nueva URL en el fichero **mi_tienda/urls.py**

```python
from django.conf.urls import url
from . import views


urlpatterns = [
    url(r'^$', views.home_view),
    url(r'^list/', views.list)
]
```
Y ahora implementamos la vista en **mi_tienda/views.py**

```python
# -*- coding: utf-8 -*-
from __future__ import unicode_literals

from django.shortcuts import render
from django.http import HttpResponse

from mi_tienda.models import Product

# Create your views here.
def home_view (request):
    return render(request, "index.html", {})

def list(request):
    objects = Product.objects.all()
    html = "<p>Listado de articulos</p>"
    for elt in objects:
        print(elt.name)
        html += '<p>'+ elt.name + ' ' + str(elt.price) + '<p>'
    return HttpResponse(html)
```

Cuando se accede al punto de entrada /list, se invoca a la función list(). Primero se leen todos los productos de la base de datos. En la variable html se coloca el código html de salida. Se utiliza un bucle para **recorrer todos los productos** y añadirlos a la **cadena html** como párrafos

En el **navegador** veremos esto:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-16.png)

Efectivamente, ahí aparecen los **tres artículos** que hemos metido antes. En esta **animación** lo vemos en funcionamiento:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-17.gif)

La **estructura de directorios final** es la siguiente:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L06-Practica-2/app-18.png)

Ya tenemos **TODOS los ingredientes** para desarrollar nuestra tienda. ¡A por ella!

## Actividades NO guiadas

* Continúa trabajando en tu tienda
* Esta es la última sesión dedicada a Django. En la próxima empezamos con la Práctica 3

# Autores

* [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)