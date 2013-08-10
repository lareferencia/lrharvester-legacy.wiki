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



