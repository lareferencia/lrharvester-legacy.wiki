### Back-end

**Plataforma Win32**

Pre-requisitos
* JVM/JDK 1.60 o superior (testeado con versión JDK 1.6.06)
* MySQL 5.x (testeado con versión 5.0.51b-community-nt-log)
* Apache Maven 2.2 o superior (testeado versión 2.2.1)

**Aclaración**

* Se supone que maven se halla en el PATH de la instalación.
* No se está incluyendo en el proceso la configuración de Apache SolR, el cual podrá ser configurado para que con posterioridad a la invocación del proceso de cosecha, transformación y validación de metadatos, pueda indexarse en el mismo, de acuerdo a las transformaciones previstas en archivo indexer.xsl.

**Instalación**

* git-clone del repositorio. Opcionalmente para plataforma Win, si no se quiere descargar el cliente git, existe la posibilidad de descargar el repositorio como archivo zip (aunque deberá actualizarse manualmente).
* Para ejecutarlo en forma autónoma desde el servlet container jetty, mover la carpeta src\main\resources\validator.datadir y el archivo backend\src\main\resources\indexer.xsl a la carpeta home del backend, es decir deberían colgar ambos de backend.
* Crear en mysql una base de datos la cual contendrá el modelo de datos del agregador.
* Configurar el acceso a esta base de datos en el archivo backend\src\main\resources\META-INF\spring\app-context.xml

Modificar la sección

```	
<bean id="dataSource"
		class="org.springframework.jdbc.datasource.DriverManagerDataSource">
		<property name="driverClassName" value="com.mysql.jdbc.Driver" />
		<property name="url" value="jdbc:mysql://localhost/nombre de la base de datos" />
		<property name="username" value="usuario" />
		<property name="password" value="clave" />
</bean>
```
* Cargar manualmente (por ejemplo desde phpmyadmin) una red nacional, con los siguientes datos de ejemplo:

```
INSERT INTO nationalnetwork (id, countryISO, name, published, runIndexing, runTransformation, runValidation, schedule_id) VALUES (1, 'PE', 'Perú', 1, 1, 1, 1, 1);
```

* Cargar manualmente (por ejemplo desde phpmyadmin) un orígen OAI-PMH, con los siguientes datos de ejemplo:

```
INSERT INTO oaiorigin (id, metadataPrefix, name, uri, network_id) VALUES
(1, 'oai_dc', 'Tesis Universidad Católica del Perú', 'http://tesis.pucp.edu.pe/oai/request', 1);
```

* Cargar manualmente un scheduler de cosecha para las redes. Para el ejemplo siguiente dejaremos programada la cosecha para los días 31 de Diciembre

`INSERT INTO schedule (id, cronExpression) VALUES (1, '00 00 00 31 12 *');`

* Con estos datos mínimos cargados en la base de datos, estamos en condiciones de dar startup de los servicios y comenzar el proceso de cosecha sobre el orígen OAI-PMH. Esto se realizará compilando la aplicación e indicando que se instancie en un servlet container jetty, el cual por default atenderá en el puerto 8090.

`mvn clean package jetty:run`

* El comando anterior descargará los plug-ins de maven especificados en el proyecto e instanciará la aplicación back-end. Al final del proceso, la misma estará lista para responder a los webservices REST.

* Con esto, podremos ya verificar si es que la plataforma ha reconocido la red creada y posteriormente iniciar el proceso de cosecha para la misma.

`http://localhost:8090/public/listNetworks`

La plataforma entonces devolverá la información de la red creada y reconocida en formato JSON

`[{"networkID":1,"country":"PE","name":"Perú","snapshotID":null,"datestamp":null,"size":0,"validSize":0}]`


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

`http://localhost:8090/rest/networkSnapshot/<ID de la red>`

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

**Validación DRIVER de los registros cosechados**

* La columna status de la base de datos indica aquellos registros que han superado el proceso de validación DRIVER. Los valores posibles son 

0 - Inválido 
1 - Válido 
2 - No verificado

* Para recuperar aquellos registros que han podido ser validados puede realizarse la siguiente instrucción SQL.

```
SELECT * FROM oairecord WHERE status=1
```

La cantidad de registros recuperados coincidirá (en este ejemplo, dado que hay un solo snapshot) con la cantidad de registros indicados en validSize, del servicio invocado.

* Estos registros son únicamente los que han superado el proceso de validación DRIVER previsto por la plataforma.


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
"content":[{"id":13,"identifier":"oai:tesis.pucp.edu.pe:123456789/1677","status":"INVALID","belongsToCollection":false,"belongsToCollectionDetails":"dc:type:Tesis;dc:type:info:eu-repo/semantics/publishedVersion"},

{"id":14,"identifier":"oai:tesis.pucp.edu.pe:123456789/1674","status":"INVALID","belongsToCollection":false,"belongsToCollectionDetails":"dc:type:Tesis;dc:type:info:eu-repo/semantics/publishedVersion"},

{"id":15,"identifier":"oai:tesis.pucp.edu.pe:123456789/1675","status":"INVALID","belongsToCollection":false,"belongsToCollectionDetails":"dc:type:Tesis;dc:type:info:eu-repo/semantics/publishedVersion"},
....

```

Como se puede observar, se devuelve como header los links para efectuar navegación en el listado de registros inválidos y posteriormente, bajo la entrada de content, se devuelve el listado indicando el oai header id de cada registro que ha resultado inválido.

**Por especificación de los requerimientos de la plataforma, en este listado aparecerá solo una aclaración relacionada con aquellos registros que han sido rechazados por el metadato dc:type**

Lo anterior, permite a primera vista, discriminar si es que el registro ha sido rechazado por un tipo no válido para LA Referencia o no:

```
{"id":15,"identifier":"oai:tesis.pucp.edu.pe:123456789/1675",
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
{"id":15,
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
{"valid":false,"fieldResults":{"dc:rights":{"fieldName":"dc:rights","mandatory":false,"valid":false,"results":[]},"dc:type":{"fieldName":"dc:type","mandatory":true,"valid":false,"results":[{"valid":false,"ruleName":"type:driver","receivedValue":"Tesis"},{"valid":false,"ruleName":"type:status","receivedValue":"Tesis"}]},"dc:subject":{"fieldName":"dc:subject","mandatory":false,"valid":true,"results":[{"valid":true,"ruleName":"subject:not_empty","receivedValue":"34"},{"valid":true,"ruleName":"subject:not_empty","receivedValue":"42"},{"valid":true,"ruleName":"subject:not_empty","receivedValue":"47"},{"valid":true,"ruleName":"subject:not_empty","receivedValue":"32"}]},"dc:creator":{"fieldName":"dc:creator","mandatory":true,"valid":true,"results":[{"valid":true,"ruleName":"creator:not_empty","receivedValue":"22"},{"valid":true,"ruleName":"creator:not_empty","receivedValue":"21"},{"valid":true,"ruleName":"creator:not_empty","receivedValue":"24"},{"valid":true,"ruleName":"creator:not_empty","receivedValue":"25"}]},"dc:format":{"fieldName":"dc:format","mandatory":false,"valid":false,"results":[]},"dc:date":{"fieldName":"dc:date","mandatory":true,"valid":true,"results":[{"valid":true,"ruleName":"date:regex","receivedValue":"2013-01-07T22:26:52Z"},{"valid":true,"ruleName":"date:regex","receivedValue":"2013-01-07T22:26:52Z"},{"valid":true,"ruleName":"date:regex","receivedValue":"2005"},{"valid":true,"ruleName":"date:regex","receivedValue":"2013-01-07"}]},"dc:identifier":{"fieldName":"dc:identifier","mandatory":true,"valid":true,"results":[{"valid":true,"ruleName":"identifier:not_empty","receivedValue":"http://tesis.pucp.edu.pe/repositorio/handle/123456789/1677"}]},"dc:description":{"fieldName":"dc:description","mandatory":false,"valid":true,"results":[{"valid":true,"ruleName":"description:not_empty","receivedValue":"1796"}]},"dc:language":{"fieldName":"dc:language","mandatory":false,"valid":true,"results":[]},"dc:relation":{"fieldName":"dc:relation","mandatory":false,"valid":false,"results":[]},"dc:title":{"fieldName":"dc:title","mandatory":true,"valid":true,"results":[{"valid":true,"ruleName":"title:not_empty","receivedValue":"110"}]}},"validationContentDetails":"dc:type:Tesis;dc:type:Tesis;;;;;;;;;;;;;;;"}
```

Como puede observarse, se presenta el análisis de cada regla aplicada al registro, con lo que en el caso anterior, vemos que

```
{"fieldName":"dc:type","mandatory":true,"valid":false,"results":[{"valid":false,"ruleName":"type:driver","receivedValue":"Tesis"},{"valid":false,"ruleName":"type:status","receivedValue":"Tesis"}]}
```

El validador ha comprobado los valores adecuados para el metadato dc:type, encontrando en la regla específica relacionada con la ocurrencia del tipo, el valor Tesis, al no poder ser mapeada con ninguno de los valores de mapeo previstos, es que se conserva con este valor, el cual hace que se deseche el registro, dado que es una regla mandatoria.