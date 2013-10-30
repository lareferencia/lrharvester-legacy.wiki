### Desarrollo de la vista

En la presente sección del documento se han detallado algunos de los escenarios considerados más relevantes a la aplicación. Se ha seleccionado como modo de graficar las conexiones entre los actores y las componentes un diagrama de actividades, si bien en estos escenarios suelen aplicarse casos de uso, los mismos han sido ya usados en el informe de requerimientos, y en este caso se pretende un nivel de detalle adicional sobre los mensajes que intercambian cada una de las componentes de la arquitectura. 

En primer lugar, se ha representado el escenario de la búsqueda desde el portal web público y la interacción con los diferentes componentes que involucra, en función de posibilitar la obtención de estadísticas de uso por parte de los usuarios.

En segundo lugar, se usará un diagrama de actividades, el cual se ha considerado como mas apropiado para dejar reflejado como es que los procesos de cosecha, validación y transformación van a funcionar, y como conectan los componentes entre sí para obtener el resultado deseado.

![](https://raw.github.com/lareferencia/main/master/backend/diagramas/arquitectura/escenario_1.png)

En la figura anterior puede apreciarse el proceso normal de acceso a los servicios por parte de un usuario registrado. Los mismos, dependiendo si posee o no rol de administrador de red nacional, consisten en la selección de bibliografía, exportación de los formatos de citas, alertas por búsquedas suscriptas y otros.

![](https://raw.github.com/lareferencia/main/master/backend/diagramas/arquitectura/secuencia_1.png)

En la figura anterior puede apreciarse el proceso de cosecha a través de un esquema de secuencia. El mismo presenta el lanzamiento automático del proceso, el inicio de la cosecha por una de las redes nacionales y a su vez que por cada registro cosechado, se realiza el proceso de validación pre-transformación, la transformación de los metadatos de acuerdo a las reglas específicas de esa red y finalmente la validación post transformación, la cual define si es que el registro finalmente se incluye o no entre los disponibilizados para el acceso público.

![](https://raw.github.com/lareferencia/main/master/backend/diagramas/arquitectura/secuencia_2.png)

Como puede observarse, de cada uno de estos eventos se almacena la información de bitácora, la cual permitirá luego informar a las redes nacionales, tanto la distribución de los metadatos pre-transformación, como los validados post-transformación, como es presentado en el Manual de Administración de las redes nacionales que puede consultarse [[aquí|Manual-del-usuario-administrador-de-la-red-nacional.]].