Para modelar la arquitectura de información considerada en el proyecto se implementó un módulo de VuFind denominado Laref (en la ruta vufind/services/Laref). Este módulo de servicios, será en el que cada clase hereda de la clase Action e implementa la el comportamiento (controller) del proceso. A cada clase generada se requiere implementar su propia interfaz. El diagrama se clases es el siguiente: 

![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_frontend/lareferencia_clases.png)

Cada clase desarrollada interactúa con las fuentes de almacenamiento, como es el caso de los WebServices, MySQL o Apache SolR para la generación de los datos que luego son enviados a las vistas. 

Como ejemplo, dado este código

Conexión a WebServices con JSON
```
$url="http://lareferencia.shell.la:8090/public/lastGoodKnowSnapshotByCountryISO/CO";
$json = file_get_contents($url);
$data = json_decode($json, TRUE);
foreach($data as $key => $value)
{
// proceso
$ni=$value;
}
```
Conexión a Solr usando simpleXML
```
$url= $vbiblio.'/biblio/select?facet=true&facet.field=countryfl=country&q=type'.urlencode(':[*TO*]').'&facet.limit=100&rows=0&facet.sort=index;
	
$xml = simpleXML_load_file($url,"SimpleXMLElement",LIBXML_NOCDATA);
if($xml ===  FALSE)
{
	   // error
}
	else 
{ 
	foreach ($xml->xpath("//lst[@name='country']/int") as $country) 
	{
           // proceso
          $pais=$country['name'];
         }
}
```
Conexión con MySQL
```

// Conexión a base de datos
mysql_connect("localhost", "usuario", "contraseña") or die(mysql_error());
mysql_select_db("vufind") or die(mysql_error());

// Ejecución de consulta y resultado
$result = mysql_query("SELECT ccode FROM geoip WHERE INET_ATON('".$getip."') BETWEEN startipi AND endipi LIMIT 1") 
or die(mysql_error()); 
while($row = mysql_fetch_array( $result )) {
$ccode= $row['ccode'];
}

```

Un ejemplo con todas estas conexiones es el requerido para generar el mapa de paises dónde se realizó una conexión al servicio de metadatos.

```

class ImpactoRec extends Action
{
    /**
     * Process parameters and display the page.
     *
     * @return void
     * @access public
     */
    public function launch()
    {
        global $configArray;
        global $interface;
		global $output; 
		 $vurl=$configArray['Site']['url'];
		 $vbiblio=$configArray['Index']['url'];
		 $vstats=$configArray['Statistics']['solr'];
	
		$output10="";
		$output11="";
		$banks = array();

	global $ccode;$ccode="";
	
			$url=$configArray['WebServices']['ws']."/public/listProviderStats";
		$json = file_get_contents($url);
		$data = json_decode($json, TRUE);
		
	$output8="";
		// Make a MySQL Connection
		$ConnectionString=$configArray['Database']['database'];	
		$connection=array();
		$connection=parse_url($ConnectionString);
		
		mysql_connect($connection['host'], $connection['user'], $connection['pass']) or die(mysql_error());
		mysql_select_db(str_replace("/","",$connection['path'])) or die(mysql_error());
		
		$output10.= "<table border='1'>";
		$output10.=  "<tr> <th>Pais</th> <th>Cuenta</th></tr>";
//		foreach($data as $red){
			foreach($data as $key => $value){
			//  echo print_r($value)."-";
			  if ($key==="content")
			  {

			  	   foreach($value as $snap){
				   foreach($snap as $key2 => $value2){
					 { 
					
					 // echo print_r($value2)."******";
					  if ($key2==="ipAddress")
					{	

						
						
							// Get all the data from the "example" table
							$result = mysql_query("SELECT ccode FROM geoip WHERE INET_ATON('".$value2."') BETWEEN startipi AND endipi LIMIT 1") 
							or die(mysql_error()); 
							while($row = mysql_fetch_array( $result )) {
							$ccode= $row['ccode'];
							}
						
					  	$output10.=  "<tr><td>$ccode</td>";
						//$output10.= "<td>".$value2."</td>";
						$valtem=$value2;
					 }
					  else if ($key2==="requestCount")
					  {
					  $banks[] = array('name'=>$ccode,'amount'=>$value2);
					  //echo $ccode."-".$value2;
					   $output10.= "<td>".number_format((int)$value2)."</td></tr>";
					 }

					  }

				    }
			        }
			  
			  
			  
				}
			}
//		}
		 $output10 .= '</table>';

		 // for search if a bank has been added into $amount, returns the key (index)
function bank_exists($bankname, $array) {
    $result = -1;
    for($i=0; $i<sizeof($array); $i++) {
        if ($array[$i]['name'] == $bankname) {
            $result = $i;
            break;
        }
    }
    return $result;
}	
		 
	// begin the iteration for grouping bank name and calculate the amount
$amount = array();
foreach($banks as $bank) {
    $index = bank_exists($bank['name'], $amount);
    if ($index < 0) {
        $amount[] = $bank;
    }
    else {
        $amount[$index]['amount'] +=  (int)$bank['amount'];
    }
}
//print_r($amount); //display 	 
//['Country', 'Consultas'],['AR',2],['AR',2]
$output11.="['Country', 'Consultas']";
foreach($amount as $a) {
$output11.=",['".$a['name']."',".$a['amount']."]";
}
//echo $output11;		  

		$interface->assign('output10',$output10);
		$interface->assign('output11',$output11);
        $interface->setTemplate('impactorec.tpl');
        $interface->setPageTitle('Impacto Por Pais Recolector');
        $interface->display('layout.tpl');
    }
}

?>

```
Se puede observar que la clase desarrollada extiende la clase Action, implementa el método launch, obtiene del archivo de configuración la URL específica en la que atiende el webservice de consulta de los servicios de estadísticas del cosechador, luego accede a la base de datos mySQL en donde se almacena la tabla xxxx, que contiene los códigos ISO de los países, para poder identificar y graficar de que país se realizó cosecha...

Finalmente se indica que se usará la plantilla impactorec.tpl y se presentará en la disposición indicada por el template layout.tpl


Cada  vista fué generada a partir del tema "Laref" derivada de la plantilla "blueprint" default de VuFind (en la ruta vufind/web/interface/themes/lareferencia/Laref). 


Las clases generadas e incorporadas al código de VuFind son las siguientes:
![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_frontend/lareferencia_diagrama1.png)

Los temas y las plantillas (tpl) correspondientes a las clases del módulo son las siguientes:
![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_frontend/lareferencia_diagrama2.png)

Relación de clases y plantillas generadas:
![](https://raw.github.com/lareferencia/main/master/imgwiki/manual_frontend/lareferencia_diagrama3.png)
 
Esta es la relación detallada de los archivos del módulo desarrollado y del tema:

<table border=1 cellspacing=0 cellpadding=0 width="90%">   
    <tr>
      <td width="40%"><p><i><span lang=EN-US style='font-size:10.0pt;font-family:
  &quot;Arial&quot;,&quot;sans-serif&quot;;color:black'>/usr/local/vufind/web/interface/themes/lareferencia/Laref</span></i></p></td>
      <td width="32%"><p><i><span lang=EN-US style='font-size:10.0pt;font-family:
  &quot;Arial&quot;,&quot;sans-serif&quot;;color:black'>/usr/local/vufind/web/services/Laref</span></i></p></td>
      <td width="27%">&nbsp;</td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>about.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>About.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Acerca del sitio</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>busquedas.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Busquedas.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Estadísticas de búsquedas</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>cosecha.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Cosecha.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Reporte de Cosechas por pais</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>cosechaad.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Cosechasad.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Usuario Administrador. Registro de detalles de cosechas por
          pais.</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>cosecha.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Cosecha.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Reporte de Cosechas por pais</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>estadisticas.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Estadisticas.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Estadísticas de uso del sitio y las colecciones, se separó en
          diferentes secciones</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>fechas.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Fechas.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Registros por fecha de publicación, gráfica de línea por año y
          enlace a colección por año</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>getInvalidRecordValidation.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>getInvalidRecordValidation.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Backend-WebService.Detalle de validación por registro por <i>snapshot</i></span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>getRecords.tpl</span></p></td>
      <td width="32%"><p><span lang=EN-US style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>getRecords.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Backend-WebService. Listado de registros inválidos por <i>snapshot</i></span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>getRecordsCSV.tpl</span></p></td>
      <td width="32%"><p><span lang=EN-US style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>getRecordsCSV.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Backend-WebService.Archivo separado por coma de los registros inválidos
          por </span><i><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>snapshot</span></i><span lang=ES style='font-size:10.0pt;
  font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black'> </span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>getRecordValidation.tpl</span></p></td>
      <td width="32%"><p><span lang=EN-US style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>getRecordValidation.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Backend-WebService.Detalle de validación por registro por <i>snapshot</i></span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>getTransformedRecordValidation.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>getTransformedRecordValidation.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Backend-WebService.Detalle de validación por registro por <i>snapshot</i></span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>impacto.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Impacto.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Impacto por país de los enlaces </span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>impactorec.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>ImpactoRec.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Impacto por recurso</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>instituciones.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Instituciones.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Listado de instituciones por instname</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>licencias.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Licencias.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Gráfica de uso de licencias y listado de tipo de licencia por
          pais.</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>mapa.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Mapa.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Mapa topográfico con el total de registros por pais.</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>material.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Material.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Gráfica por material de la colección.</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>metadataOccurrence.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>metadataOccurrence.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Backend-WebService. Listado de metadatos por <i>snapshot</i></span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>origen.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Origen.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Impacto por país de origen</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>paises.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Paises.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Estadísticas y mapa de las colecciones, se separó en diferentes
          secciones</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>pormaterial.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>PorMaterial.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Impacto por tipo de material por país</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>pormaterialp.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>PorMaterialp.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Gráfico e impacto por tipo de material por país</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>pormaterialtd.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>PorMaterialTD.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Gráfico e impacto por tipo de material por país</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>pormaterialtm.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>PorMaterialTM.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Gráfico e impacto por tipo de material por país</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>porpais.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>PorPais.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Gráfico e impacto por país por tipo de material </span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>porpaisa.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>PorPaisA.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Gráfico e impacto por tipo de material</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>porpaisr.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>PorPaisR.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Gráfico e impacto por tipo de material</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>porpaistd.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>PorPaisTD.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Gráfico e impacto por tipo de material</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>porpaistm.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>PorPaisTM.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Gráfico e impacto por tipo de material</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>rejectedField.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>rejectedField.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Conteo de registros por metadato rechazado</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>subjects.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Subjects.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Página con temas y gráfica (descontinuada)</span></p></td>
    </tr>
    <tr>
      <td width="40%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>terminos.tpl</span></p></td>
      <td width="32%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Terminos.php</span></p></td>
      <td width="27%"><p><span lang=ES style='font-size:10.0pt;font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black'>Nube de términos</span></p></td>
    </tr>
  </table>

