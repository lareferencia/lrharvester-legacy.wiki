### Back-end

**Testeado sobre: Plataforma Win32 / Plataforma Ubuntu Linux 64**

Pre-requisitos
* Sun JDK 1.70 o superior (testeado con versión JDK 1.7.25). Instrucciones de instalación en [http://storm.malditainternet.com/wp/2013/04/instalar-oracle-java-jdk-7-en-ubuntu-12-04-mint-14/](http://storm.malditainternet.com/wp/2013/04/instalar-oracle-java-jdk-7-en-ubuntu-12-04-mint-14/)
* Opcionalmente Apache 2.2 web server (Para preparar la instalación del front-end y opcionalmente para el uso de phpMyAdmin). Paquetes descargables simplemente con apt-get. 
* Apache Tomcat 7 instalado. Instrucciones de instalación [https://www.digitalocean.com/community/articles/how-to-install-apache-tomcat-on-ubuntu-12-04](https://www.digitalocean.com/community/articles/how-to-install-apache-tomcat-on-ubuntu-12-04)
* Variable JAVA_HOME seteada en función del arranque de Tomcat 7. [http://www.vitalproxy.com/vitalproxy/index.php?q=uggc%3A%2F%2Fyrncfjvgpu.pbz%2Foybt%2Fgrpuavpny-fbyhgvbaf%2Fubj-gb-vafgnyy-gbzpng7-benpyr-wnin-ncnpur-iveghnyubfgf-hohagh-12-04-ygf%2F](http://www.vitalproxy.com/vitalproxy/index.php?q=uggc%3A%2F%2Fyrncfjvgpu.pbz%2Foybt%2Fgrpuavpny-fbyhgvbaf%2Fubj-gb-vafgnyy-gbzpng7-benpyr-wnin-ncnpur-iveghnyubfgf-hohagh-12-04-ygf%2F)
* MySQL 5.x (testeado con versión 5.5.31). Instrucciones [http://www.cyberciti.biz/faq/install-mysql-server-5-on-ubuntu-linux/](http://www.cyberciti.biz/faq/install-mysql-server-5-on-ubuntu-linux/). Observar las instrucciones en este mismo wiki, relacionadas con la administración óptima del espacio en MySQL, considerando que el modelo del backend usa transacciones y motor InnoDB para sus tablas.
* Apache Maven 2.2 o superior (testeado versión 2.2.1). Instrucciones en http://shameerarathnayaka.blogspot.com.ar/2012/01/how-to-install-maven2maven3-in-ubuntu.html. 
* git 1.7.9.5 o superior (testeado versión 1.7.9.5). Instrucciones de instalación en: [http://docs.oseems.com/general/operatingsystem/ubuntu/install-git-client](http://docs.oseems.com/general/operatingsystem/ubuntu/install-git-client)
* Componente Jolokia 1.1.3. Esta componente habilita el monitoreo de JMX usado por el back-end. Descargar el WAR Agent. [http://www.jolokia.org/download.html](http://www.jolokia.org/download.html)

**Aclaración**

* No se está incluyendo en el proceso la configuración de Apache SolR, el cual podrá ser configurado para que con posterioridad a la invocación del proceso de cosecha, transformación y validación de metadatos, pueda indexarse en el mismo, de acuerdo a las transformaciones previstas en archivo indexer.xsl.

**Trabajos de configuración previos en relación a MySQL**

Debido a la administración transaccional que el módulo de back-end realiza en los procesos de cosecha y transformación de los registros, es que se ha aplicado en motor de base de datos InnoDB. El mismo genera un storage binario de las transacciones, adicionalmente a los logs de cada una de ellas. Es deseable, entonces realizar, previo a la puesta en producción de la plataforma del back-end la adaptación recomendada en el siguiente link:

[http://dev.mysql.com/doc/refman/5.0/en/innodb-multiple-tablespaces.html](http://dev.mysql.com/doc/refman/5.0/en/innodb-multiple-tablespaces.html)

Y efectuar el reinicio del servicio a traves de

`service mysql stop`
`service mysql start`


**Monitor de la JVM para ser incluído en la pieza de administración del backend. Componente Jolokia**

Resulta deseable realizar tempranamente la configuración de memoria y del protocolo JMX, el cual permitirá informar y seguir desde el backend la evolución de variables tales como espacio de heap y número de cosechas simultáneas que se están realizando. Esto se realizará con la componente Jolokia, la cual antes de iniciar ya podemos realizar el deploy a la carpeta /var/lib/tomcat7/webapps. Por ejemplo, luego de su descarga

` cp jolokia-war-1.1.3.war /var/lib/tomcat7/webapps/jolokia.war`

***

**Instalación del backend y descarga del paquete de Github**

* git-clone del repositorio. Opcionalmente para plataforma Win, si no se quiere descargar el cliente git, existe la posibilidad de descargar el repositorio como archivo zip (aunque deberá actualizarse manualmente). Este comando se invocará en una carpeta intermedia, digamos /home/<usuario>.

`git clone  git://github.com/lareferencia/main`

* Crear en mysql una base de datos la cual contendrá el modelo de datos del agregador.
* Mover los contenidos de la carpeta etc.lareferencia desde le raíz del directorio a: /etc/lareferencia/

```
cd main/backend
mv etc.lareferencia/ /etc/lareferencia

```

* En /etc/lareferencia/backend.properties deben configurarse las siguientes variables de acuerdo a la configuración del servidor:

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
Resulta importante también alterar la clave del back-end dado que la misma será la que solicite la instalación una vez instalada y en funcionamiento para la generación de las operaciones.

* Con la conexión configurada y la base de datos creada puede procederse con el deploy de las aplicaciones web. 


***

***Opción I - Deploy de test (rápido) Jetty***

**WebApp Servicios Backend**

Invocando maven desde la carpeta /backend se compila la aplicación indicando que se instancie en un servlet container jetty, el cual por default atenderá en el puerto 8090.

* `cd backend`
* `mvn clean package install jetty:run`

clean: limpia compilaciones anteriores

package: crea jars de la aplicación 

install: instala los jars en el repositorio maven local para uso posterior en la compilación del oai provider.

jetty:run: inicia la instancia jetty en el puerto 8090 (puede cambiarse configurando el pom.xml)

* Una vez terminado el proceso de descarga de los paquetes de maven requeridos por el proyecto y sus plug-ins, aparecerá en la consola, la indicación que jetty está activo y escuchando.

**Web App OAI Provider**
Invocando maven desde la carpeta /provider se compila la aplicación indicando que se instancie en un servlet container jetty, el cual por default atenderá en el puerto 8091 (se puede modificar en provider/pom.xml).

* `cd provider`
* `mvn clean jetty:run`

* Una vez terminado el proceso de descarga de los paquetes de maven requeridos por el proyecto y sus plug-ins, aparecerá en la consola, la indicación que jetty está activo y escuchando por pedidos OAI-PMH.


***Opción II - Deploy de producción - WAR - Tomcat, JBOSS, otros***

**WebApp Servicios Backend**

Invocando maven desde la carpeta /backend se compila la aplicación indicando que se cree un paquete war para ser deplegado en un servidor de aplicaciones compatible.

* `cd backend`
* `mvn clean package install war:war`

clean: limpia compilaciones anteriores

package: crea jars de la aplicación 

install: instala los jars en el repositorio maven local para uso posterior en la compilación del oai provider.

war:war: crea un archivo WAR en backend/target


* Una vez terminado el proceso de descarga de los paquetes de maven requeridos por el proyecto y sus plug-ins, en backend/target estará dispobible el archivo WAR para su despliegue en el servidor. 

**Web App OAI Provider**
Invocando maven desde la carpeta /provider se compila la aplicación indicando que se cree un paquete war para ser deplegado en un servidor de aplicaciones compatible.

* `cd provider`
* `mvn clean package war:war`

* Una vez terminado el proceso de descarga de los paquetes de maven requeridos por el proyecto y sus plug-ins, en provider/target estará dispobible el archivo WAR para su despliegue en el servidor. 

* Importante: Al desplegar los dos paquetes WAR tener la precaución de cambiarles del nombre para que las urls generadas una vez desplegados sean fáciles de referir, se sugiere backend.war y oai.war para los servicios de backend y el oai provider respectivamente. 

**Una vez desplegado el provider, el servicio estará disponible bajo la webapp en la ruta /[nombre_webapp]>/provider, en el caso de utilizar el nombre recomendado "oai" la ruta será: http://[HOST_TOMCAT]/oai/provider**