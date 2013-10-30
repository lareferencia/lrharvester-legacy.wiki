### Descripción y desarrollo de la vista

En la presente vista se detalla, por un lado de que librerías y paquetes el software se compone y por el otro, los aspectos relacionados con las implementaciones  a nivel de servidores. En el primer caso se usará un diagrama de desarrollo y en el segundo un diagrama de despliegue.

### Diagrama de desarrollo

![](https://raw.github.com/lareferencia/main/master/backend/diagramas/arquitectura/desarrollo.png)


En el diagrama anterior, se presenta una vista de los paquetes principales de la aplicación de back-end. 


### Diagrama de despliegue

![](https://raw.github.com/lareferencia/main/master/backend/diagramas/arquitectura/despliegue_2.png)

Resulta frecuente en las áreas de IT, que existan servidores especializados: Un servidor de aplicaciones, un servidor de bases de datos y otros servidores para funciones generales. 

Como puede apreciarse en la vista anterior, al momento de instanciar sobre la plataforma de IT de RedCLARA, y considerando cuestiones tales como escalabilidad, políticas de administración de servidores de IT, distintas necesidades de conectividad, caché, etc, se contempla la posibilidad que la solución agregador regional para LA Referencia se pueda encontrar distribuida en diferentes servidores (físicos o virtuales), incluso pudiendo convivir todas las particiones presentadas en un un único servidor. 

La componente de autenticación será un servicio independiente que se implementará en el marco del desarrollo del back-end y resultará consumido por ambos módulos (back-end en todos los casos, excepto procesos batch y front-end en el acceso a servicios de valor agregado).