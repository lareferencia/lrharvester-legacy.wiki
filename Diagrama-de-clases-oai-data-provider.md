El servicio de OAI Data Provider (OAI-DP) fue implementado en un proyecto separado, sin embargo utiliza (y depende) en forma integral de las clases y APIs implementadas para los servicios de back-end. Su función es exponer en forma eficiente los registros de metadatos cosechados (y aprobados mediante el proceso de validación) en forma unificada a cosechadores de terceros que implementen los mecanismos previstos por el estándar OAI-PMH. 
 
La tecnología de base utilizada es Spring, con las mismos requerimientos y estructuras que los servicios back-end. Adicionalmente se usan templates Apache Velocity (http://velocity.apache.org/) para la generación de las respuestas XML en forma eficiente y mantenible.

El servicio de OAI-DP es una aplicación web implementada según la lógica model/view/controller (MVC) con un único controlador (ProviderController) que recibe las peticiones (requests) en forma centralizadas a tráves del manejador de peticiones (defaultHandler). Según el verbo indicado y los parámetros recibidos deriva las llamadas en un objeto implementando la interfaz IProvider,  encargado de armar las respuestas y dar origen a los modelo (datos) que son luego transformados en respuestas XML mediante templates velocity (views). Este esquema ofrece una solución genérica que puede ser adaptada y soporta escenarios de cambios futuros, dado que la conexión con los datos y estructuras de almacenamiento de los metadatos se encuentra encapsulada por la interfaz IProvider. 

La clase LAReferenciaProvider implementa la interfaz IProvider, ocultando los detalles del modelo de datos a las capas superiores. Utiliza los mecanismos provistos por Spring y las persistencia de objetos JPA para obtener el conjunto de registros de metadatos solicitados en forma eficiente.

A diferencia de otra implementaciones, en este caso se decidió no mantener información de sesiones para llevar cuenta de la paginación de la cosecha, esto ahorra memoria y recursos y evita problemas asociados con la caducidad de las sesiones. En este caso el estado es mantenido y codificado por el ResumptionToken enviado en cada respuesta. La estructura del ResumptionToken codifica en forma eficiente una consulta paginada de los registros, sin importar el tiempo que haya pasado el servicio siempre responderá a la petición con los registros correspondientes.

A continuación se incluye el diagrama de las clases descriptas anteriormente y sus relaciones:

![](https://raw.github.com/lareferencia/main/master/backend/diagramas/provider.png)

