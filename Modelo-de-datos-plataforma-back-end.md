**En este apartado de describen las clases utilizadas para la persistencia de datos del back-end y su correspondiente mapeo en las tablas del modelo relacional subyacente.**

### Diagrama de clases 

Se describen a continuación las principales clases de persistencia de datos utilizadas por la plataforma back-end y el OAI Data Provider.

* NationalNetwork: 
* OAIOrigin
* OAISet
* NetworkSnapshot
* NetworkSnapshotStat
* NetworkSnapshotLog
* OAIRecord
* OAIRecordValidationResult
* OAIProviderStat


![](https://raw.github.com/lareferencia/main/master/backend/diagramas/domain_obj_a.png)
![](https://raw.github.com/lareferencia/main/master/backend/diagramas/domain_obj_b.png)


### Diagrama Entidad-Relación

El mapeo de los objectos a el modelo relacional es directo y se respetaron los nombres dados por las clases, no fue necesario utilizar relaciones complejas, en su mayoría de trata de relaciones One-To-Many gestionadas a través de una clave externa en la tabla correspondiente al objeto secundario. 

![](https://raw.github.com/lareferencia/main/master/backend/diagramas/domain_er.png)