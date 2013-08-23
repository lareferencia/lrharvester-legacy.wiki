**Webservices de acceso público**

```
http://localhost:8090/public/listNetworks
```
* Requiere: Nada
* Acción que desarrolla: Ninguna
* Retorna: el listado de las redes registradas en la plataforma, el último snapshot válido y la información relacionada con los registros cosechados y validados en el último proceso de cosecha.
* Consumido por: Front-End, sección países.


```
http://localhost:8090/public/listSnapshotsByCountryISO/<ISO>
http://localhost:8090/public/lastGoodKnowSnapshotByNetworkID/<id de la red>
```
* Requiere: ISO del país requerido o id de la red requerida
* Acción que desarrolla: Ninguna
* Retorna: El listado de todos los snapshots de cosecha, válidos e inválidos que la plataforma administra.

```
http://localhost:8090/public/lastGoodKnowSnapshotByCountryISO/<ISO>
```
* Requiere: ISO del país requerido
* Acción que desarrolla: Ninguna
* Retorna: La información del último snapshot de registros correctamente cosechado e indexado de un país.

```
http://localhost:8090/public/listNetworksHistory
```
* Requiere: Nada
* Acción que desarrolla: Ninguna
* Retorna: Retorna las redes y el listado de snapshots válidos que se administran


```
http://localhost:8090/public/listProviderStats
```
* Requiere: nada
* Acción que desarrolla: Ninguna
* Retorna: JSON con los IPs que han accedido a la pieza de OAI Data Provider ordenado de mayor acceso al menor.


```
http://localhost:8090/public/metadataOccurrenceCountBySnapshotId/<id snapshot>
```
* Requiere: id del snapshot
* Acción que desarrolla: Ninguna
* Retorna: JSON con los conteos de ocurrencias de metadatos de los registros válidos


```
http://localhost:8090/public/rejectedFieldCountBySnapshotId/<id snapshot>
```
* Requiere: id del snapshot
* Acción que desarrolla: Ninguna
* Retorna: JSON con los conteos de registros inválidos según metadato 


```
http://localhost:8090/public/listInvalidRecordsInfoBySnapshotID/<id snapshot>
```
* Requiere: id del snapshot
* Acción que desarrolla: Ninguna
* Retorna: JSON con los IDs de los registros que no superaron el proceso de validación previsto


```
http://localhost:8090/public/listInvalidRecordsInfoByFieldAndSnapshotID/<dc field>/<id snapshot>
```
* Requiere: id del snapshot, dc field (dc:creator,dc:type,dc:date, algunos de los campos mandatorios)
* Acción que desarrolla: Ninguna
* Retorna: JSON con los conteos de registros inválidos según el metadato solicitado. Permite revisar específicamente cuales registros son los que no superaron la validación de un metadato en particular. 



```
http://localhost:8090/public/validateOriginalRecordByID/<id del registro>
```
* Requiere: id del registro a verificar, se valida el xml original
* Acción que desarrolla: Ninguna
* Retorna: JSON con el informe detallado de validación del registro con la aplicación de cada regla.

```
http://localhost:8090/public/validateTransformedRecordByID/<id del registro>
```
* Requiere: id del registro a verificar, se valida el xml original
* Acción que desarrolla: Ninguna
* Retorna: JSON con el informe detallado de validación del registro con la aplicación de cada regla.

```
http://localhost:8090/public/listTransformedRecordsInfoBySnapshotID/<id snapshot>
```
* Requiere: id del snapshot
* Acción que desarrolla: Ninguna
* Retorna: JSON con los IDs de los registros transformados

```
http://localhost:8090/public/transformRecordByID/<id del registro>
```
* Requiere: id del registro a verificar
* Acción que desarrolla: Ninguna
* Retorna: JSON con el informe detallado de la transformación de un registro.


***

**Webservices de acceso restringido**

```
http://localhost:8090/rest/snapshot/<id del snapshot>
```
* Requiere: id del snapshot
* Acción que desarrolla: Ninguna
* Retorna: JSON con el estado actual del snapshot, los estados posibles pueden ser HARVESTING, RETRYING, INDEXED, VALID


```
http://localhost:8090/private/startHarvestingByNetworkID/<id de la red>
```
* Requiere: id de la red
* Acción que desarrolla: Realiza la cosecha de la red indicada 
* Retorna: Mensaje indicando el proceso de la cosecha 

```
http://localhost:8090/private/stopHarvestingBySnapshotID/<id del snapshot>
```
* Requiere: id del snapshot
* Acción que desarrolla: Detiene la cosecha indicada 
* Retorna: Mensaje indicando el éxito del proceso

***

##Explicaciones adicionales orientativas sobre el uso de los webservices##

* Verificación de las redes activas

`http://<IP>:8080/lareferencia.backend-1.0/public/listNetworks`


La plataforma entonces devolverá la información de la red creada y reconocida en formato JSON

`[{"networkID":1,"country":"<ISO pais>","name":"<Pais>","snapshotID":null,"datestamp":null,"size":0,"validSize":0}]`


***

**Invocación del proceso de cosecha a través de webservices**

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

