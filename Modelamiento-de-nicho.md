# Tutorial para utilizar los 3 programas y realizar el modelamiento de nicho utilizando Maxent, R, y QGIS
### [Paso 1](https://github.com/quipupe/species-distribution/wiki/1.-Preparando-el-set-de-datos-en-RStudio). Preparando el set de datos en RStudio

Trabajaremos con datos de la especie Polylepis sericea. Descargaremos de GBIF los datos de esta especie usando R.

### [Paso 2](https://github.com/quipupe/species-distribution/wiki/2.-Verificando-las-ocurrencias-en-QGIS). Verificando las ocurrencias en QGIS

Los datos de ocurrencia se importarán a QGIS para observarlos en un mapa. Para este paso necesitamos el shapefile de Perú.

### [Paso 3](https://github.com/quipupe/species-distribution/wiki/3.-Limpieza-de-datos-en-RStudio). Limpiando los datos en RStudio

Quitaremos datos probablemente erróneos además de datos faltantes (NA).

### [Paso 4](https://github.com/quipupe/species-distribution/wiki/4.-Creacion-de-capas-ambientales-en-RStudio-y-QGIS). Creación de capas ambientales en RStudio y QGIS

Utilizaremos RStudio para descargar capas ambientales o *layers* de Perú. En este caso las 19 capas ambientales de **bioclim** disponibles en WorldClim. Convertiremos estas capas a archivos que pueden ser cargados en QGIS y delimitaremos solo la sección correspondiente a Perú. Exportaremos estas capas para que sean leídas nuevamente en R. 

### [Paso 5](https://github.com/quipupe/species-distribution/wiki/5.-Preparacion-de-los-archivos-para-correrlos-en-Maxent). Preparación de capas para integrarlas a Maxent

En RStudio convertiremos las capas en formato **.sdat** a formato **ascii** el cual es el archivo de entrada de Maxent. Cargamos las capas en Maxent y generamos el modelamiento de nicho ecológico.

### [Paso 6](https://github.com/quipupe/species-distribution/wiki/6.-Observando-el-modelo-de-nicho-en-QGIS). Observando en QGIS el modelo generado en Maxent
La capa **Polylepis_sericea.asc** generada por Maxent es cargada en QGIS para preparar el mapa final. 

<img src="https://user-images.githubusercontent.com/65085733/81513026-f1813200-92ea-11ea-81d1-e39e0b6d0b5d.png" width = "300">

