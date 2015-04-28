
#### 0 - Requerimientos de software

* Apache HTTP Server 2.2 or later (2.2.12+)

* PHP (version 5.3.3+)

* MySQL (version 5.1.10+) o PosgreSQL 9.x+

* Java J2SE JDK (version 1.7+)


#### 1 - Install Apache HTTP Server

```
sudo apt-get -y install apache2
sudo a2enmod rewrite
sudo /etc/init.d/apache2 force-reload
```

IMPORTANT: If your VuFind instance will include records with slashes in their IDs, you need to add “AllowEncodedSlashes on” to the appropriate <VirtualHost> section of your Apache configuration!

#### 2 - Install MySQL o POSTGRESQL

#### 3 - Install PHP

Most of VuFind is written using the PHP language. We must install this next, being sure to enable modules for key technologies used by VuFind (MySQL, LDAP, etc.)

```
sudo apt-get -y install php5 php5-dev php-pear php5-json php5-ldap php5-mcrypt php5-mysql php5-xsl php5-intl php5-gd
```

Note that the php5-ldap library is only needed if you will be using LDAP authentication; you can exclude this package if you like. The php5-gd package is also optional, though including it will ensure better support for cover images. PHP's mbstring library is strongly recommended, but as of this writing, it appears to be automatically included in the php5-dev package.


#### 4 - Install the SUN Java JDK

#### 5 - Obtener Vufind2.x versión LAReferencia desde el repositorio Github

#### 6 - Install VuFind

The groundwork is set, so you can now run VuFind's install script to set up your basic configuration. You can accept the defaults for now – you can run the installer again later if you need to make changes.

```
cd /usr/local/vufind2
php install.php
```
You should also set some permissions to allow Apache to write configuration and cache files to disk:

```
sudo chown -R www-data:www-data /usr/local/vufind2/local/cache
sudo chown -R www-data:www-data /usr/local/vufind2/local/config
```

If you plan to use VuFind's command line tools, you also need a separate cache for that:

```
mkdir /usr/local/vufind2/local/cache/cli
sudo chmod 777 /usr/local/vufind2/local/cache/cli
```

#### 7 - Link VuFind to Apache

Apache needs to have some extra VuFind settings loaded. Run this command to make Apache aware of VuFind's configuration file:

```
sudo ln -s /usr/local/vufind2/local/httpd-vufind.conf /etc/apache2/conf-enabled/vufind2.conf
```

Apache needs to be restarted so the changes can take effect:

```
sudo /etc/init.d/apache2 reload
```

#### 8 - Set Up Environment Variables

Some environment variables need to be set so that VuFind-related scripts can find Java and VuFind itself. If you plan on running VuFind under a specific user account, you should set these only for that user. If you want to make the settings global for all accounts (the easiest, but not necessarily the best, approach), just run this code to add the necessary lines to a new /etc/profile.d file:

```
sudo sh -c 'echo export JAVA_HOME=\"/usr/lib/jvm/default-java\" > /etc/profile.d/vufind.sh'
sudo sh -c 'echo export VUFIND_HOME=\"/usr/local/vufind2\"  >> /etc/profile.d/vufind.sh'
sudo sh -c 'echo export VUFIND_LOCAL_DIR=\"/usr/local/vufind2/local\"  >> /etc/profile.d/vufind.sh'
```

Note: If you are using the Sun JVM instead of the default JVM, you may need to specify a different JAVA_HOME path, 
like /usr/lib/jvm/java-x-sun.

After creating the file, you must load it manually for the changes to take effect without forcing you to log out and back in again:

```
source /etc/profile.d/vufind.sh
```
