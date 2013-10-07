Arquitectura de componentes de VuFind LA-Referencia

![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_frontend/lareferencia_diagrama.png)


La última versión de la plataforma VuFind instalada en el servidor asignado quedó configurada de la siguiente manera el folder raíz del proyecto se encuentra en:

VuFind

`/usr/local/vufind`

Para el captcha y la última versión de la aplicación se habilitó el folder en:

Securimage

`/var/www/securimage2`

Se determinó junto con el equipo de trabajo de la consultoría migrar la instalación de la colección y servicio de búsqueda Solr  a la ruta del servidor de aplicaciones Tomcat donde se ejecuta el desarrollo del backend  del proyecto en la siguiente dirección con el objetivo de contar con un mejor desempeño y optimización de la aplicación:


Solr (webapp)

`/var/lib/tomcat7/webapps/solr`

Se actualizó la ruta del Solr al directorio indicado en el archivo de configuración:

Solr (folder)

`/usr/local/solr`


Solr (dir)

`/var/lib/tomcat7/webapps/solr/`


Solr (conf)

`/var/lib/tomcat7/webapps/solr/WEB-INF/web.xml`

```
<env-entry>
       <env-entry-name>solr/home</env-entry-name>
       <env-entry-value>/usr/local/solr/</env-entry-value>
       <env-entry-type>java.lang.String</env-entry-type>
</env-entry>
```

La última configuración de VuFind en el servidor quedó definida en el archivo de correspondiente, nombre del servicio, url, dirección local, el correo del administrador, el título del proyecto, el tema de la interfaz, el idioma por default, la descripción por registro y la barra lateral del lado izquierdo:

`/usr/local/vufind/web/conf/config.ini`

```
[Site]
path            = /vufind
url             = http://www.lareferencia.info/vufind
local           = /usr/local/vufind/web
email           = repositoriosla@gmail.com
title           = "LA Referencia"
theme           = lareferencia
...

language        = es
...
;tab will show by default when a record is viewed:
defaultRecordTab= Description
...
; Show sidebar on the left side instead of right
sidebarOnLeft = true
```

Se definieron las siguientes variables para la configuración dinámica del proyecto incluyendo, ruta y puerto de los servicios del backend, ocurrencias de términos para la nube de términos, código de autorización para el registro de administradores, url del servidor local, ubicación de la aplicación de captcha, ruta y puerto del Solr para estadísticas de uso, servicio de búsqueda, ruta, usuario, contraseña y base de datos e idiomas a inglés para su traducción al idioma original:

`/usr/local/vufind/web/conf/config.ini`

```
; LA-Referencia WEB SERVICES lareferencia
[WebServices]
enabled         = true
ws            	= http://www.lareferencia.info:8080/backend

; LA-Referencia mínimo ocurrencias de términos para la nube de términos
[Terminos]
enabled         = true
terminos_portada= 700
terminos_detalle= 300

; LA-Referencia código de autorización para el registro de administrador
[Admin]
enabled         = true
code 		= adminl4r3f

; LA-Referencia localhost lareferencia
[LocalHost]
enabled         = true
lht            	= http://www.lareferencia.info/

; LA-Referencia captcha lareferencia
[Captcha]
enabled       	= true
cap            	= securimage2

; This section will allow you to control whether vufind should record usage
; statistics.
[Statistics]
enabled         = true
solr            = http://www.lareferencia.info:8080/solr

; This section requires no changes for most installations
[Index]
engine         	 = Solr
url            	 = http://www.lareferencia.info:8080/solr
local        	 = /usr/local/solr
default_core     = biblio
...
[Database]
database          = "mysql://vufind:vufind@localhost/vufind"
schema_location   = /usr/local/vufind/web/conf
class_location    = /usr/local/vufind/web/services/MyResearch/lib
...
[Languages]
en = "English" 
de = "German"
es = "Spanish"
fr = "French"
it = "Italian"
ja = "Japanese"
nl = "Dutch"
pt = "Portuguese"
zh-cn = "Simplified Chinese"
zh = "Chinese"
```

Para facilitar la internacionalización y la accesibilidad del proyecto se tradujeron los términos del menú de la aplicación al inglés y los idiomas a su correspondiente expresión en su idioma, por este motivo se actualizó el archivo de configuración en español para mostrar estos términos:

`/usr/local/vufind/web/lang/es.ini`

```
;TRADUCCIÓN DE TÉRMINOS AL ESPAÑOL

;MENU LA-REFERENCIA
Countries = "Paises"
Material = "Material"
Impact = "Impacto"
About = "Acerca de "
Rights = "Licencia"
Country Map = "Mapa de la Red"
List of Harvested Institutions = "Listado de Instituciones Cosechadas"
Harvesting Statistics = "Estadística de Cosechas"
Access Maps = "Mapas de accesos"
Visitors Map = "País del visitante"
Harvesters Map ="País del recolector"
Visitors Country ="Por País Visitante"
Map by Article ="Mapa por Artículo"
Map by Report ="Mapa por Reporte"
Map by Doctoral Thesis ="Mapa por Tesis de Doctorado"
Map by Master Thesis ="Mapa por Tesis de Maestría"
By Material ="Por Tipo de Material"
Search Ranking ="Ranking de búsquedas"
Create New User Account = "Registro como usuario"
Create New Adminstrator Account = "Registro como administrador"
Material Distribution="Distribución del material"
Material Distribution by date ="Distribución del material cosechado por año"
Licence Distribution by country ="Distribución de licencias por País"
Cloud Tag ="Nube de Términos"

;IDIOMAS
Spanish=Español
German = Deutsch
French = Français
Portuguese = "Português"
Japanese = 日本語
Simplified Chinese = "中文(简体)"
Chinese = "中文（繁體）"
Italian = Italiano
Dutch = Nederlands`
```

Para la traducción de la interfaz con las plantillas Smarty se utiliza la instrucción translate que permiten definir términos y conceptos en varios idiomas: 

`/usr/local/vufind/web/interface/themes/lareferencia/header.tpl`

`<li><a href="{$url}">{translate text='Home'}</a></li>`

Que será traducido por el concepto “Home” asignado en el archivo de traducción:

`/usr/local/vufind/web/lang/es.ini`

`Home = Inicio`

Para incorporar el país en el facetado de resultado de búsquedas, además del idioma, formato, materia, autor, licencias y fecha se actualizó el archivo de configuración nuevamente a los términos en inglés y se tradujeron en el archivo correspondiente de idioma:

`/usr/local/vufind/web/conf/facet.ini`
```
[Results]
language 	= Language
country  	= Country
format   	= Format
topic_browse    = Subject
authorStr	= Author
rights	   	= Rights
publishDate 	= Date
```

Se determinó que todas las consultas y opciones del menú fueran dependientes de los países y redes incorporadas por el backend para en caso de integrar un nuevo país esto se viera reflejado en la interfaz sin cambios al código. Por esta razón se definió un arreglo global para indicar que países con su código ISO, nombre y número de registros a partir del web service listNetworks que devuelve la información en el formato JSON:

`/usr/local/vufind/web/index.php`

```
// LA-Referencia listado de redes y paises $url=$configArray['WebServices']['ws']."/public/listNetworks";
$json = file_get_contents($url);
$data = json_decode($json, TRUE);

$networks=array();
$countries=array();

$ncountry="";
$nname="";
$nvalidSize=0;

foreach($data as $red)
{
 
 foreach($red as $key => $value){
 if ($key==="country")
 {
  	$countries[$value] = true;
	$ncountry=$value;
  }
 if ($key==="name")
 {
	 $nname=$value;
	  }
	 if ($key==="validSize")
	  {
		$nvalidSize=$value;
	 	$$networks[$ncountry]=array("name"=>$nname,"validSize"=>$nvalidSize);
  	   }
   }
}
```

Este arreglo se incorporó en todos los servicios correspondientes, así como en la conformación del menú. Para recorrer el arreglo usando la sintaxis de las plantillas Smarty se utiliza el siguiente código:

`/usr/local/vufind/web/interface/themes/lareferencia/header.tpl`

```
<li>
 <a href="{$url}/Laref/Cosechas">{translate text='Harvesting Statistics'}</a>
  <ul>
   {foreach from=$networks key=key item=term}
    {foreach from=$term key=key2 item=i} 
     {if $key2 == 'name' }
      <li ><a href="{$url}/Laref/Cosecha?iso={$key}">{translate text=$i}</a></li>
     {/if}	
    {/foreach}
   {/foreach}
 </ul>	
</li>
```
Para recuperar la información con PHP se utiliza el siguiente código:

`/usr/local/vufind/web/services/laref/Cosechaad.php`

```
$ws=$configArray['WebServices']['ws'];
$lnetworks=$networks;
$ncountry=$_GET["iso"];
$nname=$lnetworks[$ncountry]['name'];
$nvalidSize=$lnetworks[$ncountry]['validSize'];

	$url=$ws."/public/lastGoodKnowSnapshotByCountryISO/$ncountry";
	$json = file_get_contents($url);
	$data = json_decode($json, TRUE);
	foreach($data as $key => $value)
	{
		if ($key==="id")
		{
			$lastid=$value;
		}
	}
```

La conexión a la base de datos también está determinada por el archivo de configuración y para realizar la conexión con PHP se utiliza el siguiente código:

`/usr/local/vufind/web/services/laref/Pormaterialp.php`

```
$lnetworks=$networks;
$ncountry="";
$nname="";
$nvalidSize=0;
   	$ncountry=$_GET["iso"];
        $nname=$lnetworks[$ncountry]['name'];
		 	
	// MySQL Connection
	$ConnectionString=$configArray['Database']['database'];	
	$connection=array();
	$connection=parse_url($ConnectionString);
	
	mysql_connect($connection['host'], $connection['user'], $connection['pass']) or die(mysql_error());
	mysql_select_db(str_replace("/","",$connection['path']))or die(mysql_error());

	$result = mysql_query("SELECT count(*) as total,red,type from record  WHERE red='".$ncountry."'  
                               group by red,type order by type") or die(mysql_error());  
	$table="";
	$list="";
	$cont=0;

	while($row = mysql_fetch_array( $result )) {
		$table.=  "{data:d".$cont.",label:'".$row['type']."'},";
		$list.="d".$cont."=[[0,".$row['total']."]],";
		$cont++;
	}	
	$list.="";
	$table.=  "";
```