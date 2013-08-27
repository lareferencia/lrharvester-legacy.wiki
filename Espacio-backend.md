### Administración del espacio en disco y configuración óptima de MySQL, modelo de datos backend

La administración del espacio en disco, puntualmente con instancias en máquinas virtuales de la plataforma puede llegar a tornarse problemático. La recomendación consiste en definir adecuadamente la configuración de MySQL, puntualmente en lo relativo a la configuración de los logs binarios de transacciones por tabla.

La configuración recomendada es la siguiente:

```
...
[mysqld]
innodb_file_per_table
...
```

Esta configuración debe aplicarse previa a la generación del modelo de datos por parte de la pieza del backend para que tome efecto. Una vez realizada esta operación, se podrá eliminar los snapshots desde el disco con las operaciones corrientes del backend (Ver administración) y luego, por medio de consola o con el utilitario phpmyAdmin, solicitar optimizar la tabla OAIRecords, la cual tiene el mayor índice de crecimiento (y volúmen)