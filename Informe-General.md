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