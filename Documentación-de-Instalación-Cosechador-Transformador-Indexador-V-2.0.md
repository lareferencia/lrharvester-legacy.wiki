## Instalación Cosechador / Validador / Transformador

### Pre-requisitos - Testing sobre Ubuntu Server LTS (12/14)

* Sun JDK 1.70 (versiones superiores no testeadas). 
Instrucciones de instalación en [http://storm.malditainternet.com/wp/2013/04/instalar-oracle-java-jdk-7-en-ubuntu-12-04-mint-14/](http://storm.malditainternet.com/wp/2013/04/instalar-oracle-java-jdk-7-en-ubuntu-12-04-mint-14/)

* Opcionalmente Apache 2.2 web server (Para preparar la instalación del front-end y opcionalmente para el uso de phpMyAdmin). Paquetes descargables simplemente con apt-get. 

* Apache Tomcat 7 instalado. [[Ajustes de memoria y garbage collector]] 
 
* PostgreSQL 9.X (Opcional no recomendado MYSQL 5.5)

* Apache Maven 3.X o superior (Importante!! No usar maven de apt - instalar manualmente)
  Instrucciones en http://shameerarathnayaka.blogspot.com.ar/2012/01/how-to-install-maven2maven3-in-ubuntu.html. 

* git 1.7.9.5 o superior (testeado versión 1.7.9.5). Instrucciones de instalación en: [http://docs.oseems.com/general/operatingsystem/ubuntu/install-git-client](http://docs.oseems.com/general/operatingsystem/ubuntu/install-git-client)

* Componente Jolokia 1.1.3. Esta componente habilita el monitoreo de JMX usado por el back-end. Descargar el WAR Agent. [http://www.jolokia.org/download.html](http://www.jolokia.org/download.html)


### Proceso de Instalación


1. Descarga del paquete de Github (git-clone del repositorio)

`git clone https://github.com/lareferencia/main.git lareferencia`

2. Estructura de la carpeta de código

```
raíz +
     |-------> backend + 
     |                 |----> etc.lrharvester (directorio modelo de configuración)
     |
     |-------> provider
     |-------> xoai-provider 
     |-------> otras directorios
```


3. Crear base de datos SQL (PGSQL/MYSQL). 

Ejemplo: 

```
Motor: PostgreSQL
nombre: backend
user: backend
passwd: 12345
```

4. Vincular (symlink) de carpeta de configuración _etc.lareferencia_  a _/etc/lrharvester_

```
sudo ln -s [RUTA_ABSOLUTA]/etc.lrharvester /etc/lrharvester
```

5. Copiar el modelo de configuración backend.properties.model para instanciarlo

```
cd   /etc/lrharvester
cp backend.properties.model backend.properties
vi backend.properties
``` 

Ejemplo:

```
# db config
db.engine = postgres
db.host=localhost
db.name=backend
db.user=backend
db.passwd=12345

# indexer config
#indexer.path=/etc/lrharvester/lr.indexer.xsl
indexer.path=/etc/lrharvester/nn.indexer.xsl
solr.url=http://localhost:8080/solr/biblio

# validator config
validator.path=/etc/lrharvester/nn.validator/

# admin config
admin.user=admin
admin.pass=admin
admin.email=dummy@gmail.com

#harvester config
harvester.max.retries = 10
harvester.retry.seconds = 3
harvester.retry.factor = 2

#repository name append config (Experimental)
#si el nombre del repositorio no se encuentra en la metadata intenta detectarlo usando una expresi�n regular
#se recomienda en false para redes nacionales
reponame.detection=false
reponame.pattern=[A-Za-z0-9-]+(\\.[A-Za-z0-9-]+)*(\\.[A-Za-z-]{2,})

#parámetros agregar reponame e instname a la metadata desde la definición de cada repositorio (solo para redes nacionales en true)
reponame.append=true
reponame.field=dc:source
reponame.prefix=reponame:

instname.append=true
instname.field=dc:source
instname.prefix=instname:

```

6. En /etc/lareferencia/backend.properties deben configurarse las siguientes variables de acuerdo a la configuración del servidor:

```
    
    dbhost=localhost
    dbname=backend
    dbuser=backend
    dbpasswd=l84884383210279
    solrxslpath=/etc/lareferencia/indexer.xsl
    solrurl=http://localhost:8080/solr/biblio
    validator.datadir=/etc/lareferencia/validator.datadir/
    backend_admin_user=admin
    backend_admin_pass=<clave>


```


7. deploy de las aplicaciones web. 


***  Deploy de test (rápido) Jetty ***

**WebApp Servicios Backend**

Invocando maven desde la carpeta /backend se compila la aplicación indicando que se instancie en un servlet container jetty, el cual por default atenderá en el puerto 8090.


```
  # dentro del directorio backend ejecutar
  mvn clean jetty:run
```

- clean: limpia compilaciones anteriores

- jetty:run: inicia la instancia jetty en el puerto 8090 (puede cambiarse configurando el pom.xml)

* Una vez terminado el proceso de descarga de los paquetes de maven requeridos por el proyecto y sus plug-ins, aparecerá en la consola, la indicación que jetty está activo y escuchando.


*** Deploy de producción - WAR - Tomcat7***

**WebApp Servicios Backend**

Invocando maven desde la carpeta /backend se compila la aplicación indicando que se cree un paquete war para ser deplegado en un servidor de aplicaciones compatible.

```
   cd backend
   mvn clean package install war:war
```

clean: limpia compilaciones anteriores

package: crea jars de la aplicación 

install: instala los jars en el repositorio maven local para uso posterior en la compilación del oai provider.

war:war: crea un archivo WAR en backend/target

* Una vez terminado el proceso de descarga de los paquetes de maven requeridos por el proyecto y sus plug-ins, en backend/target estará dispobible el archivo WAR para su despliegue en el servidor. 

