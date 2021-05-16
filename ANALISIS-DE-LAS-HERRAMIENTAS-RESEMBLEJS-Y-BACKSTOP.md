# Listado de diferencias encontradas de la version Ghost 3.3.0 a Ghost 3.42.5

|name|about|title|labels|assignees|
|--|--|--|--|--|
|Diferencia en menu|Cambio en el menu lateral izquierdo (Aparecen drafts, borradores, programados)|diferencia en menu lateral|diferencia|Ghost|
|Listado de posts|Se aumentaron las columnas de los posts (se agrego columna de enviado y abierto|diferencia en columnas post|diferencia|Ghost|
|Presentacion general del home|Se muestra un contenido diferente en el home de una version a la otra|diferencia en home|diferencia|Ghost|
|Acceso a los posts scheduled|Se presenta en el nuevo menu manera de filtrar rapidamente los posts que estan progrmaados|diferencia visualizacion de posts|diferencia|Ghost|
|Acceso a los posts publicados|Se presenta en el nuevo menu manera de filtrar rapidamente los posts que estan publicados|diferencia visualizacion de posts|diferencia|Ghost|

# Resemblejs
## Pros 
* Versatil a la hora de configurar para realizar las pruebas de regresion con diferentes opciones de presentacion, dado que permite scripts JS
* La informacion del reporte presenta las caracteristicas principales de la comparacion en cuanto a dimensionamiento y diferencias porcentuales
* Se puede configurar los colores y otros aspectos de la imagen comparativa resultante en el informe
* Se puede tomar un area en particular para el analisis de la imagen ajustando a lo que se desea comparar para optimizar el recurso computacional/tiempo

## Contras
* Aunque el reporte contiene informacion basica, no se pueden tener parametros subjetivos para permitir la comparacion, ejemplo umbrales de diferencias o deltas de diferencia entre una imagen y la otra, es decir, deberia poder tolerar lo que el probador requiera
* Hace una comparacion barriendo pixel por pixel de las imagenes y al final lo unico que hace es pintar aquellos pixeles donde no encontro igualdad, ni siquiera una similitud.

# Backstop
## Pros 
* Tiene un reporteador por defecto mas estructurado y estandar
* Permite definir umbrales de prueba
* Presenta en el reporte informacion de los que fallan/pasan de acuerdo con los umbrales de prueba

## Contras

* Opera en navegadores Headless, operando solo en CLI
* Requiere bastante trabajo cuando se manejan grandes cantidades de imagenes, se debe desarrollar codigo js para poder operarlo de una mejor manera
* Se requiere tener conocimiento en la herramienta en lenguaje de desarrollo










