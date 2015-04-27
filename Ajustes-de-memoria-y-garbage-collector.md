### Ejemplo de settings para tomcat

```
JAVA_OPTS="-Xms1024M -Xmx4096M -Dlog4j.configuration=file:/etc/lrharvester/log4j.properties -XX:MaxPermSize=256M -XX:+UseG1GC"
```

En Ubuntu JAVA_OPTS debe configurarse en /etc/default/tomcat7



