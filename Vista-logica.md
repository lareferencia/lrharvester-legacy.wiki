### Descripción de la vista

En esta vista se refleja el  modelo conceptual de la solución agregador para LA Referencia.

Como se puede apreciar en la vista lógica, se implementará y adaptarán aplicaciones y componentes pre-existentes. Esta nueva aplicación expondrá una interfaz de acceso público, la cual permitirá realizar las consultas sobre los metadatos cosechados de las redes nacionales de repositorios. Dicha interfaz web pública brindará el conjunto de servicios (básicos y de valor agregado) que son detallados en el informe de requerimientos. 

La aplicación a desarrollar implementará los casos de uso del usuario web público, identificado o sin identificar (el diagrama completo se halla en el Informe de Requerimientos).


![](https://raw.github.com/lareferencia/main/master/backend/diagramas/arquitectura/vista logica.png)


### Descripción de los módulos

**Harvesting Manager Scheduler**
Componente que controla y administra el lanzamiento progranado de los procesos de cosecha, transformación y validación sobre las redes nacionales. También sobre esta componente opera un pedido manual de cosecha libre, realizado a través de la componente del backend y las solicitudes de validación (sin considerar por ello cosecha indexada en el portal web público).

**Backend App**
Aplicación web que implementa las interfaces de administración de las redes, sus procesos de cosecha, validación y verificación.

**Public Web App (front-end)** 
Aplicación web que implementa los servicios públicos sobre los registros tales como búsqueda entre otros.

**Event Logger**
Componente encargada de persistir la bitácora de eventos relacionados con el proceso de cosecha, validación y transformación.
 
**Record Store**
Componente encargado de los servicios de almacenamiento de los registros cosechados.

**Driver Validator**

**OAI Data Provider**
Componente encargada de implementar los verbos OAI-PMH bajo el rol de DataProvider. Provisión de los sets, Identifier, etc. Provisión del set DRIVER

**Webservices interface**
Interface de comunicación entre las plataformas de backend y front-end. Detalle de los servicios implementados por la plataforma de back-end [[Aqui|Listado-de-webservices-expuestos-por-la-plataforma-del-backend]]