**En este apartado de describen las clases utilizadas para la persistencia de datos del back-end y su correspondiente mapeo en las tablas del modelo relacional subyacente.**

### Diagrama de clases 

Se describen a continuación las principales clases de persistencia de datos utilizadas por la plataforma back-end y el OAI Data Provider.

* NationalNetwork: modela la red nacional, asociada a un país, contiene además información de cuando y cómo debe ser cosechada, validada, transformada e indexada.

* OAIOrigin: modela el origen de datos OAI, la url del servicio a cosechar y mantiene una asociación con los set válidos para LAReferencia en caso de ser necesarios.

* OAISet: modela un set ( o conjunto de registros nombrado ) que se puede declarar en caso de que el origen OAI asociado exponga en forma diferenciada los registros válidos para LAReferencia.

* NetworkSnapshot: cada cosecha genera un Snapshot (captura del estado de una red en un momento dado). En sus propiedades se sumarizan las cantidades de registros válidos, transformados y totales, junto con información del estado de la cosecha. Un snapshot puede ser borrado lógicamente (se borra la información detallada de los registros y las bitácoras) pero el registro permanece para futura referencia y estadísticas de evolución de la red.

* NetworkSnapshotStat: modela las estadísticas de cada cosecha, pudiendo almacenar en forma flexible indicadores que den cuenta del estado de la red al momento de la cosecha.

* NetworkSnapshotLog: representa las entradas de la bitácora de cosecha, validación, transformación e indexación de un Snapshot activo.

* OAIRecord: modela el registro OAI. Contiene la metadata original cosechada y en forma separada la metadata transformada. También registra información de validación para el control de calidad de las redes.

* OAIRecordValidationResult: registra el detalle de la validación de cada campo de metadatos para cada registro, almacenando solamente los campos inválidos para alguna regla según el esquema de validación.

* OAIProviderStat: registra las estadísticas de uso del OAI Data provider, alamacenando la ip del cliente y la cantidad de requests realizados.


![](https://raw.github.com/lareferencia/main/master/backend/diagramas/domain_obj_a.png)
![](https://raw.github.com/lareferencia/main/master/backend/diagramas/domain_obj_b.png)


### Diagrama Entidad-Relación

El mapeo de los objectos a el modelo relacional es directo y se respetaron los nombres dados por las clases, no fue necesario utilizar relaciones complejas, en su mayoría de trata de relaciones One-To-Many gestionadas a través de una clave externa en la tabla correspondiente al objeto secundario. 

![](https://raw.github.com/lareferencia/main/master/backend/diagramas/domain_er.png)