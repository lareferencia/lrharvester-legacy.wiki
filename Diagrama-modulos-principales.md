### En la presente vista se presentará el detalle de los módulos de los que consta la solución

![](https://raw.github.com/lareferencia/main/master/backend/diagramas/arquitectura/despliegue.png)


**Harvesting Manager Scheduler**
Componente que controla y administra el lanzamiento cronológico de los procesos paralelos de cosecha, transformación y validación sobre las redes nacionales. También sobre esta componente opera un pedido manual de cosecha libre, realizado a través de la componente del backend y las solicitudes de validación (sin considerar por ello cosecha indexada en el portal web público).

**Harvester**
Componente responsable de los procesos de cosecha OAI-PMH y reporte de los problemas estructurales en la cosecha producidos.

**Validator**
Componente responsable de los procesos de validación de metadatos de los registros cosechados y del reporte de las dificultades halladas en los mismos.

**Transformer**
Componente responsable de los procesos de transformación de los metadatos dependiendo de las reglas definidas para cada red nacional.

**Aggregated Event Data Statistics Manager**
Componente que provee la información agregada para la presentación de estadísticas relacionadas con evolución del número de registros cosechados, número de errores de conexión y relacionados con los aspectos del protocolo, principales metadatos problemáticos por cada red, evolución de los problemas detectados sobre los metadatos, lo cual dará una pauta acerca del avance del proceso de adhesión a las directrices. Esta componente también administrará la provisión de información agregada acerca del uso de los objetos digitales por parte del usuario final, dirigido a los perfiles de administrador global de la plataforma y administradores de las redes nacionales, tal como es indicado en el documento de especificación de requerimientos.

**Admin/CRUD**
Administración de las tablas del modelo de datos (países, redes, orígenes OAI-PMH, etc). Ver a continuación de esta sección, el modelo de datos.

**Event Logger**
Componente encargada de persistir la bitácora de eventos relacionados con el proceso de cosecha, validación y transformación.
 
**Record Store**
Componente encargada de almacenar los registros cosechados.

**Storage Manager**
Componente encargada de administrar todas las entidades del modelo de datos.

**OAI Data Provider**
Componente encargada de implementar los verbos OAI-PMH bajo el rol de DataProvider. Provisión de los sets, Identifier, etc.

**Indexing & Search Provider**
Componente encargada de indexar y proveer los servicios de búsqueda para la componente web pública.


