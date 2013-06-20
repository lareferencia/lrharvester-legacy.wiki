### Instrucciones para la instalación del back-end

**Plataforma Win32**

Pre-requisitos
* JVM/JDK 1.60 o superior (testeado con versión JDK 1.6.06)
* MySQL 5.x (testeado con versión 5.0.51b-community-nt-log)
* Apache Maven 2.2 o superior (testeado versión 2.2.1)

**Aclaración**

* Se supone que maven se halla en el PATH de la instalación.
* No se está incluyendo en el proceso la configuración de Apache SolR, el cual podrá ser configurado para que con posterioridad a la invocación del proceso de cosecha, transformación y validación de metadatos, pueda indexarse en el mismo, de acuerdo a las transformaciones previstas en archivo indexer.xsl.

**Instalación**

* Descargar imágen zip de la carpeta back-end del repositorio de github
* Para ejecutarlo en forma autónoma desde el servlet container jetty, mover la carpeta src\main\resources\validator.datadir y el archivo backend\src\main\resources\indexer.xsl a la carpeta home del backend, es decir deberían colgar ambos de backend.
* Crear en mysql una base de datos la cual contendrá el modelo de datos del agregador.
* Configurar el acceso a esta base de datos en el archivo backend\src\main\resources\META-INF\spring\app-context.xml

Modificar la sección

`	<bean id="dataSource"
		class="org.springframework.jdbc.datasource.DriverManagerDataSource">
		<property name="driverClassName" value="com.mysql.jdbc.Driver" />
		<property name="url" value="jdbc:mysql://localhost/nombre de la base de datos" />
		<property name="username" value="usuario" />
		<property name="password" value="clave" />
	</bean>
`
* Cargar manualmente (por ejemplo desde phpmyadmin) una red nacional, con los siguientes datos de ejemplo:

`INSERT INTO nationalnetwork (id, countryISO, name, published, runIndexing, runTransformation, runValidation, schedule_id) VALUES (1, 'PE', 'Perú', 1, 1, 1, 1, 1);`

* Cargar manualmente (por ejemplo desde phpmyadmin) un orígen OAI-PMH, con los siguientes datos de ejemplo:

`INSERT INTO oaiorigin (id, metadataPrefix, name, uri, network_id) VALUES
(1, 'oai_dc', 'Tesis Universidad Católica del Perú', 'http://tesis.pucp.edu.pe/oai/request', 1);`

* Cargar manualmente un scheduler de cosecha para las redes. Para el ejemplo siguiente dejaremos programada la cosecha para los días 31 de Diciembre

`INSERT INTO schedule (id, cronExpression) VALUES (1, '00 00 00 31 12 *');`

* Con estos datos mínimos cargados en la base de datos, estamos en condiciones de dar startup de los servicios y comenzar el proceso de cosecha sobre el orígen OAI-PMH. Esto se realizará compilando la aplicación e indicando que se instancie en un servlet container jetty, el cual por default atenderá en el puerto 8090.

`mvn clean package jetty:run`

* El comando anterior descargará los plug-ins de maven especificados en el proyecto e instanciará la aplicación back-end. Al final del proceso, la misma estará lista para responder a los webservices REST.

* Con esto, podremos ya verificar si es que la plataforma ha reconocido la red creada y posteriormente iniciar el proceso de cosecha para la misma.

`http://localhost:8090/public/listNetworks`

Con esto, la plataforma devolverá la información de la red creada y reconocida en formato JSON

`[{"networkID":1,"country":"PE","name":"Perú","snapshotID":null,"datestamp":null,"size":0,"validSize":0}]`

**Invocación del proceso de cosecha**


