### Administración del espacio en disco y configuración óptima de MySQL, modelo de datos backend

La implementación de los servicios de back-end y oai-dp utiliza los mecanismos de  persistencia de datos provistos por Spring Data JPA utilizando Hibernate 4, lo que facilita la implementación y adaptación de la solución a distintos motores de base de datos con bajo o nulo impacto en el resto del código. 

En el caso de la presente implementación se utilizó MYSQL 5 y durante las etapas sucesivas del proyecto se incorporaron diversos ajustes de configuración para facilitar el mantenimiento y mejorar la performance (fine tunning) de acuerdo a los escenarios y test de stress realizados.

Se enumeran a continuación los ajustes realizados, recomendando enfáticamente implementarlos desde el comienzo (antes del primer despliegue de la aplicación) en nuevas instalaciones de la plataforma.

*Habilitación de tablas INNODB: para garantizar el buen funcionamiento de las transacciones y mejorar los tiempos de respuesta es necesario habilitar la sección de configuración innodb en el archivo de configuración de mysql de acuerdo a la documentación oficial: http://dev.mysql.com/doc/refman/5.0/es/innodb-configuration.html

*Un archivo por tabla INNODB (innodb_file_per_table): dada la constante incoporación y borrado de registos, se recomienda separar los archivos de tablas innodb (por defecto se almacenan todas en un solo archivo), esto se realiza agregando innodb_file_per_table en la sección  [mysqld] del archivo de configuración.

*Deshabilitar el log binario: el log binario, utilizado para replicación, genera crecimiento del uso de disco durante cada cosecha produciendo en poco tiempo el consumo del espacio disponible de disco. Dado que no se utilizan los servicios de replicación se recomienda apagarlo comentando las líneas: log-bin  y expire_logs_days = XX

*Ajustar el uso de memoria de INNODB: de acuerdo a la memoria física disponible es recomendable ajustar innodb_buffer_pool_size teniendo en cuenta los consumos del resto de los procesos. En el caso de la instalación actual se fijó en 2GB mejorando considerablemente el rendimiento de las consultas.

A modo de ejemplo se incluye un recorte de la sección [mysqld] del archivo de configuración de acuerdo a los puntos anteriores:

```
#log_bin                = /var/log/mysql/mysql-bin.log
#expire_logs_days       = 10
#max_binlog_size        = 100M
#binlog_do_db           = include_database_name
#binlog_ignore_db       = include_database_name

#
# * InnoDB
#
innodb_file_per_table

innodb_buffer_pool_size = 2000M
innodb_additional_mem_pool_size = 20M
innodb_log_file_size =100M
innodb_log_buffer_size = 8M
innodb_flush_log_at_trx_commit = 2
innodb_lock_wait_timeout = 300
innodb_max_dirty_pages_pct = 90
innodb_thread_concurrency =16
```

Esta configuración debe aplicarse antes de la generación del modelo de datos por parte de la pieza del backend. Una vez realizada esta operación, se podrá eliminar los snapshots desde el disco con las operaciones corrientes del backend (Ver administración) y luego, por medio de consola o con el utilitario phpmyAdmin, solicitar optimizar la tabla OAIRecords, la cual tiene el mayor índice de crecimiento (y volúmen)