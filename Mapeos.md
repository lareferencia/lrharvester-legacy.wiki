El módulo de backend incorpora en la carpeta /etc/lareferencia un folder denominado validator.datadir.
En el mismo podremos encontrar un conjunto de archivos destinados a configurar el comportamiento del software.  Como regla general, aquellos archivos que sean _translation.txt contendrán la información relacionada con los mapeos de metadatos.

El caso puntual que se intenta documentar se corresponde con el agregado de nuevos mapeos para las redes. En este caso se ha alterado el archivo /etc/lareferencia/validator.datadir/dctype.driver.translation.txt.

La idea será la de incorporar nuevos mapeos a los existentes:

```
article	info:eu-repo/semantics/article
artículo de revista	info:eu-repo/semantics/article
Artículo Internacional	info:eu-repo/semantics/article
Artículo revisado por pares	info:eu-repo/semantics/article
artículo	info:eu-repo/semantics/article
articulo	info:eu-repo/semantics/article
artigo	info:eu-repo/semantics/article
dissertação	info:eu-repo/semantics/masterThesis
doctoralThesis	info:eu-repo/semantics/doctoralThesis
informe técnico	info:eu-repo/semantics/report	
journal article	info:eu-repo/semantics/article
masterThesis	info:eu-repo/semantics/masterThesis
relátorio técnico	info:eu-repo/semantics/report
tese	info:eu-repo/semantics/doctoralThesis
tesis de doctorado	info:eu-repo/semantics/doctoralThesis
tesis de maestría	info:eu-repo/semantics/masterThesis	
tesis de maestria	info:eu-repo/semantics/masterThesis
tesis doctoral	info:eu-repo/semantics/doctoralThesis	
trabajo de grado	info:eu-repo/semantics/masterThesis
Tesis Doctorado	info:eu-repo/semantics/doctoralThesis
Tesis Magíster	info:eu-repo/semantics/masterThesis
Technical Report	info:eu-repo/semantics/report
Informe Final	info:eu-repo/semantics/report
Informe Final Proyecto Fondecyt Regular	info:eu-repo/semantics/report
Informe Final Proyecto Fondecyt Postdoctorado	info:eu-repo/semantics/report
Informe Final Proyecto Iniciación a la Investigación	info:eu-repo/semantics/report
```
La vía entonces, será la de incorporar el término a resultar encontrado en el metadato que da nombre al presente archivo (en este caso type) en dos columnas separadas por Tab. La segunda columna será el valor al cual el metadato es transformado.

Cabe destacar que la incorporación de estos mapeos puede ser revisada desde el log de Tomcat (catalina.out) el cual indicará si es que en alguna línea del archivo de configuración ha hallado un problema.

```
cargado: article	info:eu-repo/semantics/article
cargado: artículo de revista	info:eu-repo/semantics/article
cargado: Artículo Internacional	info:eu-repo/semantics/article
cargado: Artículo revisado por pares	info:eu-repo/semantics/article
cargado: artículo	info:eu-repo/semantics/article
cargado: articulo	info:eu-repo/semantics/article
cargado: artigo	info:eu-repo/semantics/article
cargado: dissertação	info:eu-repo/semantics/masterThesis
cargado: doctoralThesis	info:eu-repo/semantics/doctoralThesis
cargado: informe técnico	info:eu-repo/semantics/report	
cargado: journal article	info:eu-repo/semantics/article
cargado: masterThesis	info:eu-repo/semantics/masterThesis
cargado: relátorio técnico	info:eu-repo/semantics/report
cargado: tese	info:eu-repo/semantics/doctoralThesis
cargado: tesis de doctorado	info:eu-repo/semantics/doctoralThesis
cargado: tesis de maestría	info:eu-repo/semantics/masterThesis	
cargado: tesis de maestria	info:eu-repo/semantics/masterThesis
cargado: tesis doctoral	info:eu-repo/semantics/doctoralThesis	
cargado: trabajo de grado	info:eu-repo/semantics/masterThesis
cargado: Tesis Doctorado	info:eu-repo/semantics/doctoralThesis
cargado: Tesis Magíster	info:eu-repo/semantics/masterThesis
cargado: Technical Report	info:eu-repo/semantics/report
cargado: Informe Final	info:eu-repo/semantics/report
cargado: Informe Final Proyecto Fondecyt Regular	info:eu-repo/semantics/report
cargado: Informe Final Proyecto Fondecyt Postdoctorado	info:eu-repo/semantics/report
cargado: Informe Final Proyecto Iniciación a la Investigación	info:eu-repo/semantics/report
cargado: draft	info:eu-repo/semantics/draft
cargado: info:eu-repo/semantics/draftVersion	info:eu-repo/semantics/draft
cargado: accepted	info:eu-repo/semantics/acceptedVersion
cargado: info:eu-repo/semantics/accepted	info:eu-repo/semantics/acceptedVersion
cargado: submitted	info:eu-repo/semantics/submittedVersion
cargado: info:eu-repo/semantics/submitted	info:eu-repo/semantics/submittedVersion
cargado: published	info:eu-repo/semantics/publishedVersion
cargado: info:eu-repo/semantics/published	info:eu-repo/semantics/publishedVersion
cargado: updated	info:eu-repo/semantics/updatedVersion
cargado: info:eu-repo/semantics/updated	info:eu-repo/semantics/updatedVersion
cargado: de	deu
cargado: en	eng
cargado: en_us	eng
cargado: es	spa
cargado: esp	spa
cargado: fr	fra
cargado: fre	fra
cargado: it	ita
cargado: pt	por
cargado: Spanish	spa
```

Es decir que aparecerá una entrada en el log por cada mapeo que vaya a realizar en el proceso de transformación de los metadatos de cada archivo incorporado y con la extensión translation.

**Es necesario el reinicio de Apache Tomcat para que los cambios realizados en los mapeos surtan efecto**




