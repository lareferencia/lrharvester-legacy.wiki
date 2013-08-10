**Identificación y entrada en la plataforma de backend**

La plataforma de back-end expone servicios web de acceso público y privados. Dentro de los servicios privados se encuentra la plataforma que permite administrar las tablas de base y las operaciones que sirven para lanzar el proceso de cosecha y validación de una red. El primer paso entonces será acceder a la URL

```
http://<url>:8080/backend

```

De acuerdo a las recomendaciones de denominación de las componentes incluidas en las instrucciones de instalación de la misma. Ver sección 1. Luego de acceder a dicha URL, la plataforma de backend nos presentará la siguiente pantalla:

![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_backend/login.png)

Una vez cargado allí la identificación de la plataforma de backend configurada en /etc/lareferencia, la plataforma web, nos presentará la siguiente imágen:

![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_backend/inicial.jpg)

Como puede apreciarse, la única operación posible a este momento consiste en la carga de una red nacional. Esto implicará cargar si es que deseamos que resulte indexada, si resulte validada, si debe ser pública, al igual que presentará un asistente para definir en que momento se cosechará en forma periódica dicha red.

![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_backend/red_nacional.png)

Una vez cargada la red nacional, veremos una tabla con un conjunto de botones que permiten realizar diferentes operaciones sobre las redes nacionales:

![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_backend/tablero.png)

Terminado este proceso de carga, debemos indicar el orígen OAI-PMH a través del cual la red nacional será cosechada. Esto se hace a través del botón de la ventana interna que indica Agregar Origen.

![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_backend/origin.png)

Desde esta pantalla es posible generar mas de un orígen OAI-PMH, si bien los acuerdos de LA Referencia no contemplan dicha posibilidad, y se puede ingresar los sets específicos sobre los cuales se realizará cosecha, en caso de tener que realizar una cosecha jerárquica.

Con esto, ya estamos en condiciones de realizar nuestra primer cosecha sobre la red nacional. Esta operación la realizaremos haciendo click sobre el botón que indica cosechar. 

![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_backend/cosechando.png)

El Dashboard de administración nos irá presentando la información acerca de la cantidad de procesos concurrentes de cosecha actualmente en curso, al igual que la memoria usada para el proceso.


![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_backend/dashboard 2 cosechas.png)

Cada cosecha creará lo que se conoce como Snapshot. Un Snapshot es una "foto" de cosecha de la red. El mismo posee diferentes estados a medida que avanza el proceso de cosecha, HARVESTING, INDEXING y VALID. El snapshot alcanza el estado VALID cuando ha podido ser exitosamente indexado y por tanto, los metadatos cosechados serán visibles desde el módulo de front-end.

Es posible ver el listado de cosechas ejecutadas, e incluso el snapshot en curso, haciendo click por sobre el botón Snapshot.

![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_backend/snapshot-cosecha.png)

Se puede observar que desde esta ventana es posible acceder al Log de las cosechas, detenerla o recargar y actualizar los datos en relación a un Snapshot que esté en curso (a través del botón Recargar). 

Una vez alcanzado el estado VALID, podemos considerar que la cosecha ha finalizado, mostrándonos en la tabla, la cantidad de registros en total que fueron cosechados, a cuantos de ellos les fué aplicado el proceso de transformación de metadatos y cuantos de ellos, finalmente resultaron válidos de acuerdo a las directrices DRIVER y los acuerdos propios de LA Referencia.

![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_backend/snapshot-valid.png)

