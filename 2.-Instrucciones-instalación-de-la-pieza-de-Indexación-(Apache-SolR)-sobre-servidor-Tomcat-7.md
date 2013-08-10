### Ámbito: Ubuntu 12.04 LTS 

La componente usada de SolR se corresponde con una distribución normal de Apache SolR, solo que contempla una componente (.jar), incluída por el módulo del front-end (vuFind) el que se adiciona a las librerías que deben ser reconocidas por SolR.

**Se presupone Apache Tomcat 7 instalado y backend en funcionamiento de acuerdo a instructivo anterior**

### Pasos de instalación

* Detener Tomcat
* Instalar en /var/lib/tomcat7/webapps la aplicación solr que se encuentra en dentro de la carpeta de frontend/vufind-ubuntu/webapps/solr. Debe copiarse entonces la carpeta solr, dentro de webapps.
* Copiar a /usr/local/solr (u otra carpeta donde resulte cómodo) la carpeta solr que se encuentra dentro de front-end/vufind-ubuntu.

Estas carpetas poseen por un lado la aplicación java de Apache SolR, y por el otro, los datos con que SolR operará para cada uno de los cores. **Recordar otorgar permisos al usuario tomcat para la carpeta /usr/local/solr**

* Crear en /var/lib/tomcat7/conf/Catalina/localhost/ un archivo llamado solr.xml con el siguiente contenido:

```
<Context crossContext="true" path="/solr" docbase="/var/lib/tomcat7/webapps/solr" debug="0" reloadable="true" cachingAllowed="false" allowLinking="true">
<Environment name="solr/home" override="true" value="/usr/local/solr" type="java.lang.String">
</Environment>
</Context>
```
* Con esto se definirá el path donde se debe ubicar los archivos de los cores e índices de Apache SolR. Sobre los mismos, debe tener derechos de escritura el usuario de tomcat 7.
* El desarrollo de la componente 3, contempla 3 cores: biblio (para la información bibliográfica), stats (para las estadísticas de uso de los objetos digitales) y authorities (heredado de vuFind en su versión original pero no usado).
* Cada uno de los cores, en su carpeta de configuración debe contemplar, a diferencia de la configuración original de vuFind

```
 <!-- Used to specify an alternate directory to hold all index data
       other than the default ./data under the Solr home.
       If replication is in use, this should match the replication configuration.
  <dataDir>${solr.solr.home:./solr}/biblio</dataDir> -->

```

El área específica de definición del data dir, comentado, de modo tal que use la configuración estándar de creación de cores.

* Al reiniciar la aplicación Apache SolR es posible que en el log, se presente el siguiente error:

```
SEVERE: java.lang.NullPointerException
	at java.io.File.<init>(File.java:251)
	at au.gov.nla.solr.handler.BrowseRequestHandler.asAbsFile(BrowseRequestHandler.java:656)
	at au.gov.nla.solr.handler.BrowseRequestHandler.init(BrowseRequestHandler.java:670)
	at org.apache.solr.core.RequestHandlers.initHandlersFromConfig(RequestHandlers.java:183)
	at org.apache.solr.core.SolrCore.<init>(SolrCore.java:565)
	at org.apache.solr.core.CoreContainer.create(CoreContainer.java:463)
	at org.apache.solr.core.CoreContainer.load(CoreContainer.java:316)
	at org.apache.solr.core.CoreContainer.load(CoreContainer.java:207)
```

Este problema está indicando que la aplicación SolR, no está encontrando el jar específico creado por los desarrolladores de vuFind, en concreto browse-handler.jar, que debería estar en la carpeta lib de /usr/local/solr, de acuerdo al ejemplo aquí desarrollado.

* Para solucionar el problema anterior, puede incorporarse entre las opciones a configurar el Apache Tomcat al iniciar, la ubicación de Apache SolR. Esta acción se realizará agregando en /etc/init/d/tomcat7

```
export JAVA_HOME=/usr/lib/jvm/java-7-oracle
export JAVA_OPTS="-Xms128M -Xmx256M -XX:MaxPermSize=128M -XX:+UseParNewGC -XX:+CMSClassUnloadingEnabled -XX:+CMSPermGenSweepingEnabled -Dsolr.solr.home=/usr/local/solr"
```

Esta será la configuración de memoria recomendada para el Apache Tomcat, de modo de contemplar las configuraciones de backend al igual que la pieza de software de indexación (Apache SolR).

###Importante###

Recordar que /etc/init.d/tomcat7 invoca para las variables por defecto a /etc/default/tomcat7, con lo que estas variables podrían quedar superpuestas y nunca tomar efecto real. Para ello se recomienda o modificar /etc/default/tomcat7 o volcar estas modificaciones directamente sobre este archivo.

La parte del script donde se invoca a /etc/default/tomcat7 es 

```
if [ -f "$DEFAULT" ]; then
	. "$DEFAULT"
fi
```

###Instalación exitosa###

Si la instalación ha sido exitosa, se podrá acceder al invocar desde el navegador

```
http://<URL>:8080/solr
```

A la siguiente pantalla:

![](https://raw.github.com/lareferencia/main/master/imgwiki/solr.png)

**Compruebe de realizar el ingreso a la opción Statistics de cada core, de modo de comprobar su correcto funcionamiento**

En algunos deploys bajo determinadas configuraciones de Tomcat, se ha encontrado que se puede generar un PermGen error. Esto se puede solucionar, nuevamente en la configuración de JAVA_OPTS de /etc/default/tomcat7 agregando el siguiente parámetro

``
-XX:MaxPermSize=256m
``

###Indexación de las redes registradas en el back-end###

Dado que ya contamos con SolR instalado, verificaremos la correcta interconexión entre el módulo de back-end y la pieza de indexación generando otra cosecha, la cual en vez de terminar con un mensaje de INDEXING_FINISHED_ERROR deberá terminar el snapshot como VALID, así la invocación de

```
<URL backend>/public/listSnapshotsByCountryISO/<ISO pais>
```

Podrá devolver el siguiente listado de snapshots

```
[{"id":1,"status":"INDEXING_FINISHED_ERROR","startTime":"2013-07-29 08:25:11","endTime":"2013-07-29 08:27:52","size":1889,"validSize":1293,"transformedSize":737,"resumptionToken":"","deleted":false},{"id":2,"status":"VALID","startTime":"2013-07-30 02:46:43","endTime":"2013-07-30 02:49:21","size":1889,"validSize":1293,"transformedSize":737,"resumptionToken":"","deleted":false}]
```
El cual refleja que el último ha sido correctamente indexado