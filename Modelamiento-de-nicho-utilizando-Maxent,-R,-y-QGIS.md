# Tutorial para utilizar los 3 programas y realizar el modelamiento de nicho
## 1. Preparando el set de datos en RStudio
Instala el paquete `rgbif` en RStudio y cárgalo la biblioteca usando el comando `library`.
Recuerda que la instalación solo se realiza la primera vez que utilizarás el paquete.
Luego solo debes cargarlo.
```
install.packages("rgbif") #Solo la primera vez
library(rgbif)
```
Más información para utilizar *rgbif* en este [tutorial](https://ropensci.org/tutorials/rgbif_tutorial/)

Buscaremos las ocurrencias de *Polylepis sericea* en Perú. Para ello debemos saber el código de la especie en GBIF. 
La página de información de la especie es esta: https://www.gbif.org/species/5370573

Por lo tanto, sabemos que el código será: **5370573**

Contemos cuántos registros georeferenciados de esta especie existen en el GBIF
```
occ_count(taxonKey=5370573)
#492 resultados
occ_count(taxonKey=5370573, georeferenced=TRUE)
#300
```
También se puede usar el nombre de la especie, pero es mejor usar el código del taxón
```
occ_search(scientificName= 'Polylepis sericea', limit = 20) #Muestra los primeros 20 resultados
occ_search(taxonKey=5370573, limit = 20) #Debe dar un resultado similar al comando anterior
```
Podemos obtener solo el nombre de la especie, y los datos de latitud y longitud
```
occ_search(taxonKey=5370573, fields=c('species','decimalLatitude','decimalLongitude'), limit = 20)
```

Para nuestro ejemplo, estamos buscando las ocurrencias en Perú, el código de los países (ISO-3166-1)se obtiene desde [aquí](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
```
occ_search(taxonKey=5370573, country='PE', fields=c('species','decimalLatitude','decimalLongitude', 'elevation', 'stateProvince'), limit = 20)
#135 ocurrencias
```
Es el mismo resultado que debería obtener si hace la búsqueda directamente desde el GBIF https://www.gbif.org/occurrence/search?country=PE&taxon_key=5370573

Los resultados del paso anterior se guardan en una variable **polylepis** y luego se guardan en un archivo csv
```
polylepis <- occ_search(taxonKey=5370573, country='PE', fields=c('species','decimalLatitude','decimalLongitude', 'elevation', 'stateProvince'))
write.csv(polylepis$data, file = 'polylepis.csv', row.names = FALSE)
```
Recuerde que si uno utilizó `setwd()` al inicio los resultados se guardarán en su carpeta de Documentos, para verificar cuál es el directorio donde está trabajando utilice `getwd()`.
Verifique que tenga las 135 ocurrencias en su archivo polylepis.csv

Para importar el archivo creado utilice el comando `read.csv`
```
ocurrencias <-read.csv('polylepis.csv', header=TRUE)
head(ocurrencias) #Muestra los primeros 6 resultados
dim(ocurrencias) #Ya que hemos bajado datos para 5 variables y 135 ocurrencias debería resultar una tabla de 135 x 5
```
## 2. Verificando las ocurrencias en QGIS
Para no trabajar en la carpeta de Documentos (si es donde estaba haciendo el trabajo), copie el archivo **polylepis.csv** a otra carpeta. En mi caso, la copiaré a `C:\Users\pipor\Desktop\BIOGEO\tutorial`

Las capas o *shapefiles* de Peru se descargan desde [GADM](https://biogeo.ucdavis.edu/data/gadm3.6/shp/gadm36_PER_shp.zip).
Descomprima el arhichivo zip **gadm36_PER_shp.zip** en su carpeta de trabajo. Para mi caso, la carpeta se llama `tutorial`. Importe el archivo **gadm36_PER_1.shp** en el QGIS:

`Capa -> Añadir capa -> Añadir capa vectorial`

En la opción `Conjunto de datos vectoriales` busque el archivo **gadm36_PER_1.shp**y finalmente de clic en `Añadir`

Aparecerá esta imagen:

<img src="https://user-images.githubusercontent.com/65085733/81505722-0217b500-92b7-11ea-825c-ab65f678e3c0.png" width="600">

Ahora importe el archivo `csv` utilizando las opciones `Capa -> Añadir capa -> Añadir capa de texto delimitado`

Busque el archivo **polylepis.csv** y debe llenar los valores `Xfield` e `Yfield` con `decimalLongitude` y `decimalLatitude`, respectivamente. Finalmente, de clic en `Añadir`

Obtendrá esta imagen:

<img src="https://user-images.githubusercontent.com/65085733/81505836-e6f97500-92b7-11ea-8695-5d4470f46f5f.png" width="600">

Los puntos deben ser guardados como una nueva capa. Para ello de clic derecho en la capa **polylepis** y luego seleccione `Exportar -> Guardar objetos como` y en `Nombre del archivo` busque la carpeta **tutorial** (o donde esté trabajando) y escriba *ocurrencias*. Luego de clic en `Aceptar`. La capa se añadirá automáticamente.

Observe que hay dos puntos que se encuentran lejos de la distribución más común de la especie

<img src="https://user-images.githubusercontent.com/65085733/81505972-ddbcd800-92b8-11ea-93eb-f876d85e9ed4.png" width="600">

Si hace un zoom a los puntos observamos que corresponden a las coordenadas **-77.59 -11.06** y **-74.14 -9.18**

### Los siguientes pasos muestran cómo eliminar datos desde QGIS, esto es solo referencial. Continúe en el siguiente paso (limpieza de datos desde R)

De clic derecho en ocurrencias y luego en la opción `Abrir tabla de atributos`. Para ordenar los datos según su longitud, de clic en en `decimalLon` y busque **-74.14 -9.18**. Yo los tengo en las filas 66, 67 y 68. Estos puntos no tienen datos de elevación.

<img src="https://user-images.githubusercontent.com/65085733/81506222-74d65f80-92ba-11ea-9289-3f0ef8d66100.png" width="600">



Es posible eliminarlos desde QGIS. Fíjese que hay otros puntos sin datos de elevación. En total deben ser unos 17 puntos.  Antes de eliminarlos, encontremos también el dato 

Para el caso del dato **-77.59 -11.06**, yo lo tengo en la fila 28 si los datos están ordenados por longitud. A pesar que en el mapa lo vemos en Lima, este dato tiene la etiqueta de Áncash y además una elevación de 4350 metros, lo que no se corresponde con el punto en el mapa.
<img src="https://user-images.githubusercontent.com/65085733/81506325-1eb5ec00-92bb-11ea-8f78-817d30093ca3.png" width="600">

Es sencillo eliminar los datos faltantes (NA) a la vez y se puede hacer en RStudio. Pero recuerde que podemos tener otros problemas como en el caso del dato de Lima que está en Ancash, por ello es importante realizar el control de calidad de los datos, antes de comenzar a hacer cualquier tipo de análisis. Para este tutorial, eliminaré estos 4 puntos desde QGIS. Para ello, recuerde las posiciones de las filas cuando los datos están ordenados por longitud (28, 66, 67, 68). El archivo que estoy usando **polylepis.csv** se obtiene desde [aqui](https://drive.google.com/file/d/1NQzDdpXD7V3_YX0A9iAXU0fjurg1q3YS/view?usp=sharing)

En la tabla de atributos seleccione el ícono de lápiz que activa la opción `Conmutar al modo de edición`. Selecciona las  celdas que quiera borrar con la tecla `Ctrl` y luego elimínelas con el ícono rojo de trash o `Borrar objetos seleccionados` y luego guarde la edición dando clic en el diskette. 

<img src="https://user-images.githubusercontent.com/65085733/81506592-02b34a00-92bd-11ea-825a-fbcf1cae9924.png" width="600">


Observará que los puntos desaparecieron del mapa.

<img src="https://user-images.githubusercontent.com/65085733/81506710-efed4500-92bd-11ea-8c7a-e182e8bd321e.png" width="600">

La capa de ocurrencias se exporta nuevamente como `csv` si da clic derecho y escoge `Exportar -> Guardar objetos como` y en `Formato` escoge `Valores separados por comas [CSV]` 

Sin embargo, hacerlo desde QGIS puede generar confusión ya que la tabla de atributos no tiene el mismo orden que el archivo `csv`. Para ello es mejor utilizar R. 

Cargue el dataframe **ocurrencias** y ordénelo según longitud
```
ocurrencias[order(ocurrencias$decimalLongitude),]
```
Los puntos que debemos eliminar corresponden en este dataframe a las filas 87, 132, 133, 134
```
ocurrencias[-c(87, 132, 133, 134), ] #Nos mostrará una tabla sin esas filas
```
Pero ya que estamos en R, hagamos un buen control de calidad y eliminemos todas las ocurrencias que tengan datos faltantes `NA`
```
ocurrencias_editado <-ocurrencias[-c(87, 132, 133, 134), ]
dim(ocurrencias_editado) #Teníamos 135 ocurrencias y quitamos cuatro por lo tanto el resultado debe ser 131
na.omit(ocurrencias_editado) #Quitamos los datos que tengan datos NA
ocurrencias_final <- na.omit(ocurrencias_editado)
dim(ocurrencias_final) #La tabla final tendrá 85 datos
```
Preparemos el archivo para maxent, solo incluirá las primeras 3 columnas, species, longitude y latitude
```
ocurrencias_maxent <- ocurrencias_final[,c(1,2,3)]
write.csv(ocurrencias_maxent, file = 'polylepis_maxent.csv', row.names = FALSE) #recuerde que el archivo se guarda en su working directory
```


# Notas adicionales
La función `occ_search` tiene varios parámetros para descargar diferentes variables.
https://www.rdocumentation.org/packages/rgbif/versions/2.2.0/topics/occ_search

