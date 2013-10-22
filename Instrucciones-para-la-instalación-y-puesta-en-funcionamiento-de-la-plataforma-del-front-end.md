##Ámbito de aplicación Ubuntu 12.04 LTS###

**Importante**: Se asumen pre-instalados Apache 2.2 de los repositorios verificados por Ubuntu, MySQL server 5.5 instalado con los medios habituales (apt-get) de la distribución de Ubuntu y el módulo de back-end instalado y funcionando de acuerdo a los instructivos anteriores, al igual que el módulo de indexación (Apache SOLR) tanto como verificada su interconexión.

* En primer lugar se descargán los módulos básicos de PHP para admitir el funcionamiento de la versión customizada de vuFind que se ha generado. Esto se realizará con las instrucciones:

```
apt-get -y install php5 php5-dev php-pear php5-ldap php5-mysql php5-xsl php5-pspell php5-gd php5-curl
```

* En segundo lugar, se habilitará el módulo rewrite de apache y se reiniciará el servicio

```
a2enmod rewrite
service apache2 restart
```

* En tercer lugar, verificaremos la versión de PHP instalada, la cual no puede ser menor que la versión 5.2 para garantizar el buen funcionamiento de vuFind. Verificaremos asimismo los módulos de PHP que han sido instalados en función de verificar su correcta instalación.

![](https://raw.github.com/lareferencia/main/master/imgwiki/php1.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/php2.png)

**Importante**: Todos las operaciones siguientes deberán realizarse como administrador.

* Con posterioridad al git-clone del repositorio, ingresar en la carpeta frontend descargada, y copiar en la dirección pública la versión vufind-ubuntu/vufind

`sudo mv vufind-ubuntu/vufind /var/www`

* Dar permisos de ejecución al script "install"

`sudo cd /var/www/vufind`

`sudo chmod 755 install`

* Ejecutar el script de instalación

`sudo /var/www/vufind/install`

* Asignar base de datos [vufind], usuario de base de datos[vufind] y contraseña[vufind] junto con la contraseña del root de MySQL. Se creará la base de datos, el usuario y se cargarán todos los datos necesarios a la base de datos.

![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf427.png)

* Se actualizará PEAR y se instalarán plantillas SMARTY en el sistema

![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf428.png)

* Al terminar la instalación se deberá vincular Apache a Vufind y reiniciar el servidor

`sudo mv /var/www/vufind/httpd-vufind.conf /etc/apache2/conf.d`

`service apache2 restart`

* Alternativamente se puede verificar la base de datos con la creación de la base de datos, ingresando con el usuario y contraseña asignados, se localizarán las siguientes tablas
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf453.png)

* Antes de verificar la ejecución del proyecto se deberá de asegurarse que Apache tenga permisos para escribir en los siguientes directorios:

```
sudo chown www-data:www-data /var/www/vufind/interface/compile
```

```
sudo chown www-data:www-data /var/www/vufind/interface/cache
```

* Para activar en el registro de usuario y de administrador se debe de activar el servicio de captcha el cual utiliza también la base de datos mysql, el servicio de captcha se encuentra en vufind-ubuntu/securimage y simplemente hay que copiarlo al folder raiz del servidor apache

`sudo mv vufind-ubuntu/securimage /var/www`

* Para verificar que no exista error en el servicio de captcha consultamos el siguiente test

`http://<url>/securimage/securimage_test.php`

* Para verificar el funcionamiento del captcha consultamos el siguiente formulario

`http://<url>/securimage/example_form.php`

* Si existe algún problema con el funcionamiento del captcha podemos asignar al usuario de apache el control del folder

`sudo chown -R www-data:www-data /var/www/securimage`

* Es muy importante verificar las rutas a los folders y servicios en archivo "/var/www/conf/config.ini" de que deben de estar de acuerdo a la instalación local:
```
[Site]
path            = /vufind
; URL and local are optional; VuFind will attempt to auto-detect if omitted:
url             = http://localhost/vufind
local           = /usr/local/vufind/web
email           = administrador@mail.com
title           = "LA Referencia"
theme           = lareferencia`

; LA-Referencia WEB SERVICES lareferencia
[WebServices]
enabled         = true
ws            = http://localhost:8080/backend

; LA-Referencia mínimo ocurrencias de términos para la nube de términos
[Terminos]
enabled         = true
terminos_portada= 50
terminos_detalle= 1

; LA-Referencia código de autorización para el registro de administrador
[Admin]
enabled         = true
code 		= adminl4r3f

; LA-Referencia localhost lareferencia
[LocalHost]
enabled         = true
lht            = http://localhost/

; LA-Referencia captcha lareferencia
[Captcha]
enabled       = true
cap            = securimage

; This section will allow you to control whether vufind should record usage
; statistics.

[Statistics]
enabled         = true
solr            = http://localhost:8080/solr

; This section requires no changes for most installations
[Index]
engine          = Solr
url             = http://localhost:8080/solr
local           = /var/solr
default_core    = biblio

; This section needs to be changed to match your installation path
; and database connection information

[Database]
database          = "mysql://vufind:vufind@localhost/vufind"
; These paths may be absolute (starting with /) or relative to [Site][local]
; setting above (omit leading /).
schema_location   = /var/www/vufind/web/conf
class_location    = /var/www/vufind/web/services/MyResearch/lib
require_prefix    =
class_prefix      =
quote_identifiers = 1
debug             = 0
```

Prestar especial atención al área

```
[LocalHost]
enabled         = true
lht            = http://localhost/
```

Esto debe ser reemplazado con el IP o nombre del servidor donde se halla instalada la aplicación dado que es lo que habilita al acceso por las diferentes opciones del menú.


Por otro lado, si ha modificado las opciones por default de acceso a la base de datos, deberá modificar la sección 

```
[Database]
database          = "mysql://vufind:vufind@localhost/vufind"
```

Colocando 

```
database          = "mysql://vufind:<usuario>@localhost/<clave>"
```


Por último, a medida que vaya agregando redes a la aplicación seguramente querrá ajustar los parámetros de visualización de los términos más frecuentes del home. La sección

```
[Terminos]
enabled         = true
terminos_portada= 50
terminos_detalle= 1
```







* Verificamos el acceso al servicio desde un navegador (este servicio consulta el Solr previamente indexado por el backend) :
`http://<url>/vufind`

* Verificamos la creación de la base de datos y las tablas correspondientes.

* Podemos realizar varias consultas y verificar estadísticas de la colección.


