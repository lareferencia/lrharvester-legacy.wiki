Para la operación de VuFind se utiliza la base de datos vufind en MySQL para el registro de usuarios, búsquedas, comentarios, listas de favoritos, etiquetas y sesiones. En este caso se adecuó la tabla de usuarios (user) para considerar el país, la institución y registrar el usuario administrador (país). Otras tablas que se incorporaron a la base de datos MySQL para la operación y requerimientos fueron captcha_codes, geoip, geoip6, países y record.

![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_frontend/base_datos_vufind.png)

Documentación de las tablas

* comments - tabla que almacena los comentarios realizados por el usuario con respecto a cada recurso
 * id - numero secuencial autoincremental
 * user_id - identificador de usuario 
 * resource_id - identificador del recurso
 * comment - comentario realizado
 * created - fecha de registro del comentario

* resource - tabla que almacena los recursos almacenados por el usuario y registrados en su lista
 * id - numero secuencial autoincremental (resource_id en otras tablas)
 * record_id - identificador único del recurso
 * title - título del recurso
 * source - fuente del recurso (por default vuFind)

* resource_tags - tabla que almacena los identificadores de las etiquetas asociadas a un recurso
 * id - numero secuencial autoincremental
 * resource_id - identificador único del recurso
 * tag_id - identificador único de la etiqueta
 * list_id - identificador único de la lista
 * user_id - identificador único del usuario
 * posted - fecha de registro de la etiqueta

* tags - tabla que almacena las identificar las etiquetas registradas
 * id - numero secuencial autoincremental
 * tag - etiqueta

* user_list - tabla que almacena las listas por usuario
 * id - numero secuencial autoincremental
 * user_id - identificador de usuario
 * title - nombre de la lista
 * description - descripción de la lista
 * created - fecha de creación de la lista
 * public - indicador de lista pública o privada

* user_resource - tabla que almacena los recursos por usuario
 * id - numero secuencial autoincremental
 * user_id - identificador de usuario
 * resource_id - identificador del recurso
 * list_id - identificador de lista
 * notes - comentario
 * saved - fecha de creación del recurso

* record - tabla que almacena los enlaces a repositorios (tabla añadida al proyecto)
 * id - numero secuencial autoincremental
 * ipaddress - dirección IP del usuario
 * pagina - página de dónde se realiza el enlace
 * url - dirección a dónde se realiza el enlace
 * oid - identificador único de registro
 * tipo - tipo de material (para estadísticas)
 * ccode - código ISO del pais de origen de la consulta
 * red - red a la que pertenece el recurso
 * títle - título del recurso
 * social - enlace a redes sociales

* captcha_codes - tabla que utiliza la aplicación Securimage (tabla añadida al proyecto)
 * id - clave secuencial
 * namespace - default
 * code - código en minúsculas
 * code_display - código desplegado
 * created - fecha de creación

* geoip - tabla de localización de ip (tabla añadida al proyecto)
 * startip - ip inicial
 * endip - ip final
 * startipi - ip inicial numérico
 * endipi - ip final numérico
 * ccode - código ISO de país
 * country - nombre de país (inglés)

* geoip6 - tabla de localización de ip (tabla añadida al proyecto)
 * startip - ipv6 inicial
 * endip - ipv6 final
 * startipi - ipv6 inicial numérico
 * endipi - ipv6 final numérico
 * ccode - código ISO de país
 * country - nombre de país (inglés)

* user - tabla de registro de usuarios y administradores (tabla modificada)
 * id - numero secuencial autoincremental
 * username - identificador del usuario
 * password - constraseña del usuario (en texto)
 * firstname - nombre del usuario
 * lastname - apellido del usuario
 * email - correo electrónico
 * cat_username - usuario del catálogo (no utilizado)
 * cat_password - contraseña del catálogo (no utilizado)
 * college - institución (no utilizado)
 * major - carrera (no utilizado)
 * home_library - biblioteca (no utilizado)
 * created - fecha de creación
 * laref_country - codigo ISO del país del usuario
 * laref_institution - institución del administrador
 * admin_country - país del administrador

* change_tracker - tabla de registro de servidor oai  (tabla no utilizada en este momento)
 * id - número consecutivo autoincremental
 * core - colección
 * first_indexed - fecha de primer registro
 * last_indexed - fecha de último registro
 * last_record_change - fecha de actualización
 * deleted - fecha de eliminación

* oai_resumption - tabla de consultas de oai  (tabla no utilizada en este momento)
 * id - número consecutivo autoincremental
 * params - parámetro de consulta
 * expires - fecha de caducidad 

En la tabla record se registran las estadísticas de impacto por país, por red y por tipo de material para cada enlace a los repositorios realizado en la interfaz web de LA-Referencia.  Esto permite generar el mapa topográfico estadístico y las gráficas de consulta. 

Las tablas geoip y geoip6 contienen catálogos de rangos de IP para identificar el país y la tabla países incluye los nombres de los países en español. Las tablas geoip y geoip6 fueron creadas por MaxMind y se distribuyen con licencia Creative Commons Attribution-ShareAlike 3.0 Unported License como hacen constar en la siguiente dirección: 

http://dev.maxmind.com/geoip/legacy/geolite/#License

La tabla de países es un derivado del archivo creado por OpenGeoCode.Org y liberado como dominio público en octubre del 2011 como se indica en el archivo: 

http://opengeocode.org/download/countrynames.txt
 
La tabla captcha_code almacena los códigos generados por el proceso de validación de registro de usuario de manera temporal. La aplicación que se utiliza para la generación de códigos captcha es Securimage que se distribuye bajo licencia BSD como hace constar en su sitio 

http://www.phpcaptcha.org/

En el caso de la instalación de la distribución la creación de tablas y el registro de la información de las tablas se realiza con el script localizado en :
main/frontend/vufind-ubuntu/vufind/mysql.sql