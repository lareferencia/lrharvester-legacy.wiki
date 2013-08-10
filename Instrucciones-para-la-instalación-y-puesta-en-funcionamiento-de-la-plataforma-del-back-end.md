### Back-end

**Testeado sobre: Plataforma Win32 / Plataforma Ubuntu Linux 64**

Pre-requisitos
* Sun JDK 1.70 o superior (testeado con versión JDK 1.7.25). Instrucciones de instalación en [http://storm.malditainternet.com/wp/2013/04/instalar-oracle-java-jdk-7-en-ubuntu-12-04-mint-14/](http://storm.malditainternet.com/wp/2013/04/instalar-oracle-java-jdk-7-en-ubuntu-12-04-mint-14/)
* Opcionalmente Apache 2.2 web server (Para preparar la instalación del front-end y opcionalmente para el uso de phpMyAdmin). Paquetes descargables simplemente con apt-get. 
* Apache Tomcat 7 instalado. Instrucciones de instalación [https://www.digitalocean.com/community/articles/how-to-install-apache-tomcat-on-ubuntu-12-04](https://www.digitalocean.com/community/articles/how-to-install-apache-tomcat-on-ubuntu-12-04)
* Variable JAVA_HOME seteada en función del arranque de Tomcat 7. [http://www.vitalproxy.com/vitalproxy/index.php?q=uggc%3A%2F%2Fyrncfjvgpu.pbz%2Foybt%2Fgrpuavpny-fbyhgvbaf%2Fubj-gb-vafgnyy-gbzpng7-benpyr-wnin-ncnpur-iveghnyubfgf-hohagh-12-04-ygf%2F](http://www.vitalproxy.com/vitalproxy/index.php?q=uggc%3A%2F%2Fyrncfjvgpu.pbz%2Foybt%2Fgrpuavpny-fbyhgvbaf%2Fubj-gb-vafgnyy-gbzpng7-benpyr-wnin-ncnpur-iveghnyubfgf-hohagh-12-04-ygf%2F)
* MySQL 5.x (testeado con versión 5.5.31). Instrucciones [http://www.cyberciti.biz/faq/install-mysql-server-5-on-ubuntu-linux/](http://www.cyberciti.biz/faq/install-mysql-server-5-on-ubuntu-linux/)
* Apache Maven 2.2 o superior (testeado versión 2.2.1). Instrucciones en http://shameerarathnayaka.blogspot.com.ar/2012/01/how-to-install-maven2maven3-in-ubuntu.html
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

***Carga de datos básicos***

* Dado que las tablas del modelo de datos del backend ya se hallan generadas, podemos cargar manualmente (por ejemplo desde phpmyadmin) una red nacional, con los siguientes datos de ejemplo:

```
INSERT INTO NationalNetwork (id, countryISO, name, published, runIndexing, runTransformation, runValidation, scheduleCronExpression) VALUES (1, '<ISO país>', '<nombre desarrollado país>', 1, 1, 1, 1, '00 00 00 31 12 *');
```

* Cargar manualmente (por ejemplo desde phpmyadmin) un orígen OAI-PMH, con los siguientes datos de ejemplo:

```
INSERT INTO OAIOrigin (id, metadataPrefix, name, uri, network_id) VALUES
(1, 'oai_dc', 'Tesis Universidad Católica del <País>', '<url>/oai/request', 1);
```

* Estas cargas manuales serán reemplazadas pronto por el desarrollo de la interfaz administrativa para el rol de administrador de la plataforma.

* Con los pasos anteriores, podremos ya verificar si es que la plataforma ha reconocido la red creada y posteriormente iniciar el proceso de cosecha para la misma.

`http://localhost:8090/public/listNetworks`

o en el caso de resultar instanciado en un Tomcat

`http://<IP>:8080/lareferencia.backend-1.0/public/listNetworks`


La plataforma entonces devolverá la información de la red creada y reconocida en formato JSON

`[{"networkID":1,"country":"<ISO pais>","name":"<Pais>","snapshotID":null,"datestamp":null,"size":0,"validSize":0}]`


***

**Invocación del proceso de cosecha**

* El proceso de cosecha de cada red se puede invocar manualmente, invocando un servicio REST, el pre-requisito es conocer el ID de la red, como se mostrado anteriormente sería el número que acompaña a networkID.

`http://localhost:8090/private/harvester/<ID de la red>`

En el caso del ejemplo que llevamos, sería

`http://localhost:8090/private/harvester/1`

Con esto, la plataforma enviará un mensaje en texto que indicará que se halla cosechando la red identificada con el número 1 y generará los registros cosechados y transformados de acuerdo a las reglas de transformación en la tabla oairecord.


***

**Verificación en línea del estado de la cosecha**

* Cada red posee un snapshot, el cual puede imaginarse como una "foto" de una cosecha en particular. Los registros cosechados se hallan relacionados con esa instancia de cosecha, la cual puede o no finalizar exitosamente.

* Para revisar todos los snapshots de una red en particular puede usarse la invocación al siguiente servicio

````
http://localhost:8090/public/listSnapshotsByCountryISO/<ISO pais>
```

Con esto, se presentarán todos los snapshots de la red, en tiempo real en relación a los procesos que se halla realizando

```
{
  "transformedSize" : 1637,
  "size" : 1637,
  "deleted" : false,
  "endTime" : 1371748541000,
  "startTime" : 1371744849000,
  "validSize" : 14,
  "status" : "INDEXING_FINISHED_ERROR",
  "resumptionToken" : "",
  "links" : [ {
    "rel" : "self",
    "href" : "http://localhost:8090/rest/networkSnapshot/1"
  }, {
    "rel" : "networkSnapshot.networkSnapshot.network",
    "href" : "http://localhost:8090/rest/networkSnapshot/1/network"
  } ]
}
```

En el caso mostrado con anterioridad, mostrará los estados HARVESTING o, como en el presente caso, INDEXING_FINISHED_ERROR, dado que no ha sido posible encontrar el servicio para indexar los registros.

***

**Listado de registros que han presentado dificultades en el proceso de validación DRIVER**

* Es parte de los objetivos de la plataforma conocer los errores en la aplicación de las directrices que cada uno de los registros presenta. A tal fin, es posible usar un webservice implementado por la plataforma del back-end, la cual presentará en forma paginada el listado de registros que no han superado los procesos de validación.

* Para esto, es preciso conocer el ID del snapshot del cual se quiere extraer este listado

```
http://localhost:8090/public/listInvalidRecordsInfoBySnapshotID/<ID snap>
```

Y la plataforma devolverá un listado como el siguiente:

```

{"links":[{"rel":"next","href":"http://localhost:8090/public/listInvalidRecordsInfoBySnapshotID/1?page=1&size=100"},
{"rel":"first","href":"http://localhost:8090/public/listInvalidRecordsInfoBySnapshotID/1?page=0&size=100"},{"rel":"last","href":"http://localhost:8090/public/listInvalidRecordsInfoBySnapshotID/1?page=16&size=100"},
{"rel":"self","href":"http://localhost:8090/public/listInvalidRecordsInfoBySnapshotID/1?page=0&size=100"}]
,"sort":null,"totalPages":17,
"numberOfElements":100,
"totalElements":1623,
"firstPage":true,
"lastPage":false,
"size":100,
"number":0,
"content":[{"id":13,"identifier":"oai:tesis.edu.al:123456789/1677","status":"INVALID","belongsToCollection":false,"belongsToCollectionDetails":"dc:type:Tesis;dc:type:info:eu-repo/semantics/publishedVersion"},

{"id":14,"identifier":"oai:tesis.edu.al:123456789/1674","status":"INVALID","belongsToCollection":false,"belongsToCollectionDetails":"dc:type:Tesis;dc:type:info:eu-repo/semantics/publishedVersion"},

{"id":15,"identifier":"oai:tesis.edu.al:123456789/1675","status":"INVALID","belongsToCollection":false,"belongsToCollectionDetails":"dc:type:Tesis;dc:type:info:eu-repo/semantics/publishedVersion"},
....

```

Como se puede observar, se devuelve como header los links para efectuar navegación en el listado de registros inválidos y posteriormente, bajo la entrada de content, se devuelve el listado indicando el oai header id de cada registro que ha resultado inválido.

**Por especificación de los requerimientos de la plataforma, en este listado aparecerá solo una aclaración relacionada con aquellos registros que han sido rechazados por el metadato dc:type**

Lo anterior, permite a primera vista, discriminar si es que el registro ha sido rechazado por un tipo no válido para LA Referencia o no:

```
{"id":15,"identifier":"oai:tesis.edu.al:123456789/1675",
"status":"INVALID",
"belongsToCollection":false,
"belongsToCollectionDetails":"dc:type:Tesis;dc:type:info:eu-repo/semantics/publishedVersion"},
```

Como puede verse, se indica que el status es inválido, no ha podido ser mapeado en un tipo en particular y no ha validado el metadato dc:type para DRIVER, puede verse que el contenido de este metadato es Tesis y en otra ocurrencia: info:eu-repo/semantics/publishedVersion (valor el cual ha sido agregado por el proceso de transformación). Al no poder mapear con  un tipo válido de LA Referencia, el registro es rechazado.

***

**Detalle del diagnóstico de validación de cada registro**

* Contando con el informe de la sección anterior, es que podrán determinarse los registros cosechados inválidos, puede que con el detalle basado en el metadato dc:type resulte suficiente para la revisión o puede que se requiera un diagnóstico detallado de la validación del registro.
* Para la invocación del webservice de validación DRIVER, es preciso conocer el ID interno (otorgado por la plataforma) del mismo, y presente en el primer elemento de la devolución en el listado anterior

```
{"id":13,
```

```
http://localhost:8090/private/validateRecordByID/<ID del registro>
```

Y para nuestro ejemplo:

```
http://localhost:8090/private/validateRecordByID/13
```

Lo cual retornará

```
{"valid":false,"fieldResults":{"dc:rights":{"fieldName":"dc:rights","mandatory":false,"valid":false,"results":[]},"dc:type":{"fieldName":"dc:type","mandatory":true,"valid":false,"results":[{"valid":false,"ruleName":"type:driver","receivedValue":"Tesis"},{"valid":false,"ruleName":"type:status","receivedValue":"Tesis"}]},"dc:subject":{"fieldName":"dc:subject","mandatory":false,"valid":true,"results":[{"valid":true,"ruleName":"subject:not_empty","receivedValue":"34"},{"valid":true,"ruleName":"subject:not_empty","receivedValue":"42"},{"valid":true,"ruleName":"subject:not_empty","receivedValue":"47"},{"valid":true,"ruleName":"subject:not_empty","receivedValue":"32"}]},"dc:creator":{"fieldName":"dc:creator","mandatory":true,"valid":true,"results":[{"valid":true,"ruleName":"creator:not_empty","receivedValue":"22"},{"valid":true,"ruleName":"creator:not_empty","receivedValue":"21"},{"valid":true,"ruleName":"creator:not_empty","receivedValue":"24"},{"valid":true,"ruleName":"creator:not_empty","receivedValue":"25"}]},"dc:format":{"fieldName":"dc:format","mandatory":false,"valid":false,"results":[]},"dc:date":{"fieldName":"dc:date","mandatory":true,"valid":true,"results":[{"valid":true,"ruleName":"date:regex","receivedValue":"2013-01-07T22:26:52Z"},{"valid":true,"ruleName":"date:regex","receivedValue":"2013-01-07T22:26:52Z"},{"valid":true,"ruleName":"date:regex","receivedValue":"2005"},{"valid":true,"ruleName":"date:regex","receivedValue":"2013-01-07"}]},"dc:identifier":{"fieldName":"dc:identifier","mandatory":true,"valid":true,"results":[{"valid":true,"ruleName":"identifier:not_empty","receivedValue":"http://tesis.edu.al/repositorio/handle/123456789/1677"}]},"dc:description":{"fieldName":"dc:description","mandatory":false,"valid":true,"results":[{"valid":true,"ruleName":"description:not_empty","receivedValue":"1796"}]},"dc:language":{"fieldName":"dc:language","mandatory":false,"valid":true,"results":[]},"dc:relation":{"fieldName":"dc:relation","mandatory":false,"valid":false,"results":[]},"dc:title":{"fieldName":"dc:title","mandatory":true,"valid":true,"results":[{"valid":true,"ruleName":"title:not_empty","receivedValue":"110"}]}},"validationContentDetails":"dc:type:Tesis;dc:type:Tesis;;;;;;;;;;;;;;;"}
```

Como puede observarse, se presenta el análisis de cada regla aplicada al registro, con lo que en el caso anterior, vemos que

```
{"fieldName":"dc:type","mandatory":true,"valid":false,"results":[{"valid":false,"ruleName":"type:driver","receivedValue":"Tesis"},{"valid":false,"ruleName":"type:status","receivedValue":"Tesis"}]}
```

El validador ha comprobado los valores adecuados para el metadato dc:type, encontrando en la regla específica relacionada con la ocurrencia del tipo, el valor Tesis, al no poder ser mapeada con ninguno de los valores de mapeo previstos, es que se conserva con este valor, el cual hace que se deseche el registro, dado que es una regla mandatoria.