##Ámbito de aplicación Ubuntu 12.04 LTS###

**Importante**: Se asumen pre-instalados Apache 2.2 de los repositorios verificados por Ubuntu, MySQL server 5.5 instalado con los medios habituales (apt-get) de la distribución de Ubuntu y el módulo de back-end instalado y funcionando de acuerdo a los dos instructivos anteriores, al igual que el módulo de indexación (Apache SOLR) tanto como verificada su interconexión.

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

`sudo mv vufind-ubuntu/vufind/httpd-vufind.conf /etc/apache2/conf`

`sudo /etc/init.d/apache2 reload`

* Alternativamente se puede verificar la base de datos con la creación de la base de datos, ingresando con el usuario y contraseña asignados, se localizarán las siguientes tablas
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf453.png)

* Antes de verificar la ejecución del proyecto se deberá de asegurarse que Apache tenga permisos para escribir en los siguientes directorios:

`sudo chown www-data:www-data /var/www/vufind/interface/compile`

`sudo chown www-data:www-data /var/www/vufind/interface/cache`



* Verificamos el acceso al servicio desde un navegador (este servicio consulta el Solr previamente indexado por el backend):
http://localhost/vufind

* Podemos realizar varias consultas y verificar estadísticas de la colección:
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf434.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf435.png)