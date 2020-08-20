<h1 div align="center">Informe General</h1>

<h2>Presentación</h2>
<p div align="justify">
Uno de los objetivos de la asignatura Practicum 1.2 es el conglomerar los conocimientos adquiridos del resto de materias con el fin de simular un proyecto profesional que haga uso de cada uno de estos. Para este caso se planteo la realización de un análisis exploratorio de datos (EDA por sus siglas en ingles) a un dataset de con más de 600000 registros. Para poder realizar este proyecto exitosamente se planteo los siguientes objetivos: 
<br/>
<br/>
<b>Base de datos </b>
<br/>

1. Implementar la información en una base de datos relacional (MySql), para esto se deberá dividir la información o tabla plana dada para este proyecto en una serie de tablas relacionales. 

2. Los campos o atributos representados por números (Provincia y cantón) se deberá investigar su representación y adjuntar esa información al proyecto 

<br/>
<b> Programación Avanzada </b>
<br/>

1. Mediante el uso de la Plataforma Databricks crear un dataframe con la información del proyecto

2. Realizar una depuración de la información para eliminar datos extraños o dañinos para el análisis de información 

3. Generar una serie de consultas con su respectivo visualización. 

</p>
<h2>Contexto</h2>
<br\>
<p div align="justify">
La información que se verá a continuación fue obtenida de la página www.ecuadorencifras.gob.ec, el cual recopila información concerniente al entorno social, económico y distributivo en el país. Esta tiene como temática principal el estado de empleo y subempleo durante los años 2015 a 2019, el cual está distribuido en grupos de ocupación y ramas de actividades. Además, presenta la localización de donde se hizo (provincia y cantón), rasgos generales del individuo, como son la etnia, género y estado civil.</p>
 
<h2>Desarrollo </h2>

<h3> Consulta 1: Promedio del ingreso laboral por cada provincia </h3>

<div align="center">
<img src ="https://github.com/edgarguamo/ProjectPracticum/blob/master/ImagesWiki/consulta1Prac.png">
</div>

En esta primera consulta se muestran los resultados de los promedios de los encuestados según la provincia a la cual pertenecían. Como podemos observar en el gráfico estadístico la provincia con el promedio de ingreso laboral más alto es Galápagos, en el segundo lugar se encuentra la provincia de Pichincha y en tercer puesto Tungurahua. Es interesante que la provincia de galápagos tenga un promedio tan alto que comparado con el segundo puesto es casi el doble.


<h3> Consulta 2: Sumatoria total del ingreso laboral por cada provincia </h3>

<div align="center">
<img src ="https://github.com/edgarguamo/ProjectPracticum/blob/master/ImagesWiki/consulta2Prac.png">
</div>

Para la segunda consulta, se obtuvo el resultado de una sumatoria total por parte del ingreso laboral de las personas encuestadas agrupadas según su provincia. Gracias a esta consulta y a su respectiva gráfica, se puede observar que la provincia de Pichincha tiene la mayor cantidad de ingreso laboral, lo cual puede ser debido al gran numero de habitantes que se encuentran en la misma.

<h3> Consulta 3: Distribución de etnias </h3>

<div align="center">
<img src ="https://github.com/edgarguamo/ProjectPracticum/blob/master/ImagesWiki/consulta3Prac.png">
</div>

Para la tercera consulta, se solicitaba el porcentaje de las etnias de todo el ecuador.Estos resultados nos servirían de guía para las siguientes consultas, que fueron realizadas de manera mas profunda de acuerdo a los resultados obtenidos que se pueden observar en la gráfica.

<h3> Consulta 4: Etnia que genera más ingresos a través de los años </h3>

<div align="center">
<img src ="https://github.com/edgarguamo/ProjectPracticum/blob/master/ImagesWiki/consulta4Prac.PNG">
</div>

<p div align="justify">
Para tener un panorama más financiero del dataset se decidió realizar una consulta que reflejara el nivel de ingresos que generaba cada etnia. Como resultado se muestra que la etnia mestiza es, por mucho, la primera en esta investigación. si revisamos consultas anteriores nos daremos cuenta que esto se debe al número de personas que se siente representas en este grupo. Así mismo, pasa con el resto de etnias, pero ¿Solo el número es el único influyente? La respuesta es no, otro factor investigable afecta esto y es el nivel académico que posee cada individuo. Por lo que se vio concerniente investigar este apartado.

<h3> Consulta 5: Etnia distribuida por nivel de instrucción </h3>

![](https://github.com/edgarguamo/ProjectPracticum/blob/master/ImagesWiki/consulta5Prac.PNG)

Con esta consulta se busca conocer que tan influyente es el nivel de instrucción con relación a la anterior consulta. El resultado generado mostró que datos parecidos para todas las etnia ya que todas tienen una misma tendencia de crecimiento y decrecimiento, diferenciando unicamente a estos por la cantidad de individuos que conforma cada grupo, eso si, cabe recalcar que la etnia mestizos tiene un mayor crecimiento en la educación secundaria si se le compara al resto. 

<h3> Consulta 6: Etnia distribuida por genero y nivel de instrucción </h3>

<div align="center">
<img src ="https://github.com/edgarguamo/ProjectPracticum/blob/master/ImagesWiki/consulta6Prac.PNG">
</div>

Con la información previamente administrada se vio pertinente ver la distribución de los géneros, el resultado obtenido mostró una predominancia del sexo masculino en todos niveles de instrucción, lo que da a entender que aun existe una persistencia en lo que se refiere a los estándares educativos entre el hombre y la mujer. Por otro lado, cabe destacar que los niveles de personas analfabetas son considerables y que el grupo de alfabetización son por mucho más pequeñas, lo que nos da la certeza de que los procesos de alfabetización que ha generado el estado a través de los años han tenido un impacto, pero que aun esta muy lejos de llegar a erradicar el analfabetismo. 

<h3> Consulta 7: Estado civil distribuido por genero </h3>

<div align="center">

![consulta7](https://github.com/edgarguamo/ProjectPracticum/blob/master/ImagesWiki/consulta7Prac.PNG)
</div>

Con la septima consulta se obtuvo el número de personas tanto hombres y mujeres que pertenecen a cada una de las categorías existentes en estado civil, la tabla resultante muestra que la mayoria de tanto hombres como mujeres estan casados, en segundo lugar están las personas solteras y en tercer lugar se encuentran en unión libre. Lo más recalcable es que a pesar de que en las categorías separado, viudo y divorciado existen más mujeres que hombres y en el resto de categorías con más datos existen más hombres que mujeres.

<h3> Consulta 8: Estado civil distrivuido por provincias </h3>

<div align="center">

![consulta8](https://github.com/edgarguamo/ProjectPracticum/blob/master/ImagesWiki/consulta8Prac.PNG)
</div>

En la octava consulta se opto por obtener el número de personas en cada provincia que se encuentran en cada una de las categorías de estado civil, lo que se puede apreciar en la tabla es que en casi todas las provincias la mayoría de personas están casadas y en segundo lugar están solteras, pero existen otras provincias en las que la categoría con más personas es unión libre.

<h3> Consulta 9: Nivel de ingresos por estado civil en la provincia de loja </h3>

<div align="center">

![consulta9](https://github.com/edgarguamo/ProjectPracticum/blob/master/ImagesWiki/consulta9Prac.PNG)
</div>

Por último, se obtuvo el promedio del nivel de ingresos de cada categoría de estado civil de las personas que viven en Loja. En la tabla resultante se puede apreciar que las personas casadas tienen en promedio un sueldo mayor al resto de categorías, seguido por las personas divoriciadas. Esto puede ser debido a que las personas casadas suelen ser personas que ya se establecen y buscan un trabajo con una paga mayor, al tener que mantener una familia y las personas divorciadas de la misma forma pueden conservar el mismo trabajo el cual tenian cuando estaban casadas por lo que el sueldo promedio de estos es casi el mismo que el sueldo promedio de las personas casadas.