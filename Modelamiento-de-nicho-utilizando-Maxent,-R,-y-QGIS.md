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
Para no trabajar en la carpeta de Documentos (si es donde estaba haciendo el trabajo), copie el archivo **polylepis.csv** a otra carpeta. En mi caso, la copiaré a **C:\Users\pipor\Desktop\BIOGEO\tutorial**

Abra el QGIS e importe el archivo `csv`


# Notas adicionales
La función `occ_search` tiene varios parámetros para descargar diferentes variables.
https://www.rdocumentation.org/packages/rgbif/versions/2.2.0/topics/occ_search

