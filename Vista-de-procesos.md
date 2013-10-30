### Descripción de la vista

En la presente vista, se desarrollarán brevemente los procesos concurrentes que se administrarán desde la aplicación. Se considera esta vista particularmente aplicable a los procesos de back-end automáticos relacionados con la cosecha, potencial transformación y validación de los metadatos cosechados.

Como puede apreciarse, existirán diferentes procesos asociados con las interfaces de administración de la aplicación, la interfaz web destinada al público y el scheduler (planificador)  de las cosechas, el cual tendrá un funcionamiento automático.

![](https://raw.github.com/lareferencia/main/master/backend/diagramas/arquitectura/procesos.png)

Como se desprende de esta vista, una de las decisiones tomadas en base a la observación de las plataformas de agregadores pre-existentes (ver informe de evaluación de plataformas) es que el módulo Harvesting Scheduler generará procesos independientes, cada uno de los cuales realizará las operaciones de cosecha, transformación y validación.

En principio, se estima que cada proceso independiente estará relacionado con una red nacional, es decir que será posible realizar el proceso integral de cosecha en paralelo por cada una de las redes nacionales (implementando una  cola de atención de las mismas). Dado que el proceso de cosecha de un origen es un proceso secuencial, no paralelizable, no es posible implementar concurrencia más allá de las distintas redes independientemente del número de registros que contengan.

Esta decisión ha sido tomada priorizando el aprovechamiento de recursos que la plataforma de IT de la RedCLARA puede proveer en cuanto a conectividad y específicamente en cuanto a ancho de banda, permitiendo así acelerar los tiempos de cosecha de la red regional como un todo.

También la decisión anterior, se basa en que se ha considerado que no resulta factible que todas las redes nacionales puedan proveer una cosecha OAI-PMH incremental (al menos con las implementaciones tecnológicas existentes de las redes a la fecha de creación de este documento).