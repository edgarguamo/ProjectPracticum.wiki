<h2 div align = 'center'> Implementación de la información a una Base de datos SQL </h2>

<p div align = 'justify'>
Una de las partes fundamentales para el desarrollo de este proyecto es la implementación de la dataset a una base de datos relacional, para esto se opto por emplear al MySql como gestor de este tipo de base datos. Pero como el documento entregado estaba condensado en una sola tabla (tabla plana) y parte de la información estaba codificada, como era el caso de las columnas de y provincias, se vio necesario realizar un tratamiento de la información. 
</p>
<h3> Diseño Relacional</h3>
<p div align = 'justify'>
El primer paso que se opto fue la creación de un diseño relacional, para esto se procedió a normalizar la información para obtener tablas y relaciones de tercer orden, ya que, debido a los conocimientos adquiridos en la materia de "Bases de Datos Avanzada" a partir de este orden la probabilidad de que exista la necesidad de crear tablas extra o malinterpretar relaciones es menor. Como resultado se obtuvo el siguiente diseño:
</p>

<div align="center">
<img src ="https://github.com/edgarguamo/ProjectPracticum/blob/master/MySQL/modeloRelacional.PNG" width= 70%>
</div>

<p align = "justify">
Una vez desarrollado el diseño Entidad-Relación se continuo con la construcción del modelo lógico, durante este no se vio la necesidad de crear tablas intermedias, ya que, como se puede observar la imagen anterior toda la información esta conectada a una sola entidad el cuál es persona, además de, que todas las relaciones existentes es se una a muchas (1:m). 
</p>

<div align="center">
<img src ="https://github.com/edgarguamo/ProjectPracticum/blob/master/ImagesWiki/Dise%C3%B1oLogico.png" width= 70%>
</div>

<p align = "justify">
Antes de poder realizar el modelo físico se vio necesario alterar la información de la tabla general inicial al igual que agregar más tablas esto con el fin de que la distribución de información sea exacta a las planteadas en el modelo anterior, además, se aprovecho para generar la estructura de inserción de información empleando la misma herramienta Excel.
</p>

<div align="center">
<img src ="https://github.com/edgarguamo/ProjectPracticum/blob/master/MySQL/DatosEnExcel.png" width= 70%>
</div>

<p align = "justify">
Posteriormente se genero la estructura de las tablas empleando el lenguaje SQL y la sintaxis de Mysql, en total se desarrollaron 10 tablas con sus respectivos atributos. Además para como medida extra, se generaron los respectivos `drops` los cuales realizan la eliminación de tablas, esto fue con la intención de probar el script de una manera más efectiva. 
</p>

<div align="center">
<img src ="https://github.com/edgarguamo/ProjectPracticum/blob/master/MySQL/Script.jpg" width= 70%>
</div>

<p align = "justify">
La carga de la información duro unos 50 minutos (promedio entre los tres computadores) y para comprobar que la información fue ingresada correctamente se realizo la siguiente consulta 
</p>

<div align="center">
<img src ="https://github.com/edgarguamo/ProjectPracticum/blob/master/MySQL/BaseMySQL.jpg" width= 70%>
</div>

<p align = "justify">
Como se pudo comprobar la información de la tabla fue ingresada correctamente y se puede realizar consultas en ella. Como dato a destacar durante el proceso de testeo los IDE empleados sufrieron varias congelaciones o retrasos al momento de realizar las consultas por lo que se pudo apreciar el alcance que tienen este tipo de base de datos. 
</p>

