**Proceso realizado para verificar la primera versión liberada de la plataforma**

Equipo
* Mac OS X versión 10.7.4
* 2GHz Intel Core i7
* 4GB DDR3

Software
* VirtualBox (Oracle VM) versión 4.2.8 r83876
* ubuntu-12.04.2-desktop-amd64.iso

Máquina Virtual
* 15 GB
* 2 GB RAM
* Ubuntu

Instalación en este orden
* Actualización del sistema

`sudo apt-get dist-upgrade`

`sudo shutdown -r now`

* Instalación del JDK 7 de Oracle

`sudo add-apt-repository ppa:webupd8team/java`

`sudo apt-get update`

`sudo apt-get install oracle-java7-installer`

`sudo update-java-alternatives -s java-7-oracle`

verificado con:

`java -version`

`javac -version`

* Apache 

`sudo apt-get -y install apache2`

`sudo a2enmod rewrite`

`sudo /etc/init.d/apache2 force-reload`

verificando con 

http://localhost

* MySQL (asignando password de root)

`sudo apt-get -y install mysql-server`

verificando con

`mysql -u root -p`

![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf401.png)

* PHP 5
 
`sudo apt-get -y install php5 php5-dev php-pear php5-ldap php5-mysql php5-xsl php5-pspell php5-gd`

verificando con 

`php -version `

* Apache Maven

Descargar del sitio de Maven apache-maven-3.1.0-bin.tar.gz

`tar -xvf apache-maven-3.1.0-bin.tar.gz `

`sudo cp -R apache-maven-3.1.0 /usr/local `

`sudo ln -s /usr/local/apache-maven-3.1.0/bin/mvn /usr/bin/mvn `

verificar  con

`mvn -version `

* PHPMyAdmin (asignando el servidor Apache y agregando usuario y contraseña de administración)

`sudo apt-get install phpmyadmin`

Editar /etc/apache2/apache2.conf y agregar :

Include /etc/phpmyadmin/apache.conf

Reiniciar apache y verificar :

`sudo service apache2 restart`

http://localhost/phpmyadmin

![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf402.png)


* git

`sudo apt-get install git-core`

`sudo apt-get update`

`sudo apt-get install libcurl4-gnutls-dev libexpat1-dev gettext libz-dev libssl-dev build-essential`

**Instalación del Backend, OAI Provider y Frontend**

![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf403.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf404.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf405.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf406.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf407.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf408.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf409.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf410.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf411.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf412.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf413.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf414.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf415.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf416.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf417.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf418.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf419.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf420.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf421.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf422.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf423.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf424.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf425.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf426.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf427.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf428.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf429.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf430.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf431.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf432.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf433.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf434.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf435.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf436.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf437.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf438.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf439.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf440.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf441.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf442.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf443.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf444.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf445.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf446.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf447.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf448.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf449.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf450.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf451.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf452.png)
![](https://raw.github.com/lareferencia/main/master/imgwiki/instalacion_ubuntu/lrf453.png)