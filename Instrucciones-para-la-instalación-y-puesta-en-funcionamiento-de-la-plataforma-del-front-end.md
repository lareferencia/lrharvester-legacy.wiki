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

* Previo git-clone del repositorio copiar en la dirección pública la versión vufind-ubuntu/vufind

`sudo mv vufind-ubuntu/vufind /var/www`

* Dar permisos de ejecución al script "install"

`sudo mv vufind-ubuntu/vufind /var/www`

* Vincular Apache a Vufind y reiniciar el servidor

`sudo mv vufind-ubuntu/vufind/httpd-vufind.conf /etc/apache2/conf`
`sudo /etc/init.d/apache2 reload`
