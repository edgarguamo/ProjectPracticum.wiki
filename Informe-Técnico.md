<div align = "center">

# Informe técnico
</div>

## Introducción:
En esta página, se especifican todos los métodos utilizados para este proyecto, en primer lugar, se debe aclarar que para este proyecto se decidió utilizar la herramienta Databricks, junto con el lenguaje de programacion Scala 2.11 y Spark 2.4.5.

## Librerías:
En primer lugar, se importan dos librerías, estas fueron utilizadas para poder tratar los datos de forma correcta y así mismo que las consultas realizadas puedan ser analizadas con tablas de datos y visualizaciones. Las librerías importadas fueron: 

* org.apache.spark.sql.types._: Esta librería facilita la creación de un esquema de datos mediante la importación de datos del tipo DataType. Estos son los tipos de datos utilizados en bases de datos SQL. Como por ejemplo `IntegerType` el cual representa los datos del tipo `Integer`.

* org.apache.spark.sql.functions._: Esta librería por su parte facilita las consultas al traer métodos utilizados en SQL como el método `avg()` para obtener el promedio de un conjunto de datos.

## Estructura de datos:
Para que los datos puedan ser importados correctamente primero se creó una estructura para recibir dichos datos, la cual fue declarada de la siguiente forma:

```scala

val myDataSchema = StructType(
    Array(
        StructField("id",DecimalType(26,0), true),
        StructField("anio", IntegerType, true),
        StructField("mes", IntegerType, true),
        StructField("provincia", IntegerType,true),
        StructField("canton", IntegerType, true),
        StructField("area", StringType, true),
        StructField("genero", StringType, true),
        StructField("edad", IntegerType, true),
        StructField("estado_civil", StringType, true),
        StructField("nivel_de_instruccion", StringType, true),
        StructField("etnia", StringType, true),
        StructField("ingreso_laboral", IntegerType, true),
        StructField("condicion_actividad", StringType, true),
        StructField("sectorizacion", StringType, true),
        StructField("grupo_ocupacion", StringType, true),
        StructField("rama_actividad", StringType, true),
        StructField("factor_expansion",DoubleType,true)
        )
    );

```

Los métodos y clases utilizados fueron:

* StructType: Esta es una clase la cual se utilizó para especificar el esquema que se utilizara para el DataFrame a utilizar, creando columnas de datos complejas.

* StructField: Esta es una clase se utiliza en conjunto de la descrita anteriormente, se utiliza para establecer una columna dentro del esquema. Se utiliza la siguiente estructura para ello: `StructField("nombre_columna", tipo de dato, true/false)`. Como se describe anteriormente, primero de describe el nombre de la columna, seguido del tipo de dato de la columna y por último se escribe true o false, esto para definir si la columna puede tener datos nulos o no.

## Datos:
Después de crear el esquema, el siguiente paso fue importar los datos con los que se van a trabajar, esos fueron facilitados por el docente a cargo en un archivo CSV. Para esto, en primer lugar, se creó una variable de tipo Array a la cual se la nombro  data, luego se utilizaron una serie de métodos para las especificaciones generales del mismo. Se utilizo el siguiente código:

```scala
val data = spark
.read
.schema(myDataSchema)
.option("header", "true")
.option("delimiter","\t")
.csv("/FileStore/tables/Datos_ENEMDU_PEA_v2.csv")
```
### Métodos:
* Read: El método `.read` sirve para declarar que se van a leer datos de una fuente externa, dentro de este método también se pueden especificar otras condiciones o especificaciones que tendrá la tabla de datos.

* Schema: El siguiente método a utilizar fue `.schema()` el cual sirve para especificar cuál es el esquema que se va a utilizar para la tabla de datos. En este caso se utilizó `myDataSchema`, mismo que fue creado en el punto anterior.

* Option: Este es un método que en spark es utilizado para agregar manualmente una opción, condición o especificar algo en el dato. En este caso se utilizó para especificar que la tabla tendrá un encabezado, de esta forma, el programa toma el primer dato de cada columna como el encabezado de la misma, luego se utilizó este método por segunda vez para especificar que cada dato está separado un de otro por un `tab`.

* CSV: Por último, se utiliza el método `.csv()` para ambos, especificar que el archivo que se va a leer será uno del tipo CSV y especificar la ruta en la que se encuentra el archivo.

Después de crear la tabla, para poder asegurarnos que se importaron correctamente los datos se utiliza el método `.show` de la siguiente forma: `data.show`

## Nombres de provincias y cantones:
Después de crear la tabla anterior, pudimos notar que solamente contenía el id de las provincias y los cantones, debido a esto se decidió agregarle a la tabla los nombres de los cantones y de las provincias. Para esto se pueden utilizar dos opciones:

### Opcion 1: 
Gracias a la herramienta Databricks es posible, por así decirlo, cambiar el lenguaje de programacion de un bloque por lo que se pueden crear tablas y agregarle datos a las mismas mediante SQL. Se puede realizar de la siguiente forma:

```sql
DROP TABLE IF EXISTS PROVINCIA;

CREATE TABLE PROVINCIA
(codProv CHAR(2) NOT NULL,
provincia VARCHAR(30) NOT NULL
);

Insert Into provincia values('01','Azuay ');
Insert Into provincia values('02','Bolivar');
Insert Into provincia values('03','Cañar');
Insert Into provincia values('04','Carchi');
Insert Into provincia values('05','Cotopaxi');
Insert Into provincia values('06','Chimborazo');
Insert Into provincia values('07','El Oro');
Insert Into provincia values('08','Esmeraldas');
Insert Into provincia values('09','Guayas');
Insert Into provincia values('10','Imbabura');
Insert Into provincia values('11','Loja');
Insert Into provincia values('12','Los Ríos');
Insert Into provincia values('13','Manabi');
Insert Into provincia values('14','Morona Santiago');
Insert Into provincia values('15','Napo');
Insert Into provincia values('16','Pastaza');
Insert Into provincia values('17','Pichincha');
Insert Into provincia values('18','Tungurahua');
Insert Into provincia values('19','Zamora Chinchipe');
Insert Into provincia values('20','Galapagos');
Insert Into provincia values('21','Sucumbios');
Insert Into provincia values('22','Orellana');
Insert Into provincia values('23','Santo Domingo de los Tsachilas');
Insert Into provincia values('24','Santa Elena ');
```
### Opcion 2:
La segunda opcion por la que optamos fue la de crear un archivo CSV con los nombres de las provincias y cantones junto con sus id manualmente e importar este archivo de la misma forma en que se importó la primera tabla. Primero se crea un esquema para las tablas:

```scala
val provincesSchema = "idProv INT, ProvinciaS STRING"
val cantonesSchema = "idCanton INT, Cantones STRING"
```
En este caso no se utilizaron las clases StructField's debido a la simpleza de las mismas. Simplemente se especifica el nombre de la tabla seguido por el tipo de dato que contendrá escrito en mayúsculas como se pudo presenciar.

El segundo paso fue crear una variable que contenga la tabla de la misma forma en la que se creó la primera:
```scala
val dataProvincias = spark
.read
.schema(provincesSchema)
.option("charset", "ISO-8859-1")
.option("header", "true")
.csv("/FileStore/tables/Provincias.csv")

val dataCantones = spark
.read
.schema(cantonesSchema)
.option("charset", "ISO-8859-1")
.option("header", "true")
.csv("/FileStore/tables/Cantones_1_.csv")
```
La única diferencia que se tiene con el código utilizado por primera vez es que el chartset va a ser diferente esta vez, por lo que se utiliza el método `.option()` para especificar esta condición.

## Agregar nombres a la tabla principal:
Después de crear una tabla con los nombres de las provincias y otra con los nombres de los cantones el siguiente paso fue agregar estos datos a la tabla principal. Para esto se creó una tabla auxiliar de la siguiente forma:

```scala
val aux = data.join(dataProvincias, data("provincia")=== dataProvincias("idProv"), "inner").join(dataCantones, data("canton") === dataCantones("idCanton"), "inner").drop("provincia", "idProv", "idCanton", "canton")
```
Ahora, el siguiente paso fue crear una nueva variable con la nueva tabla de datos y comprobar que, si se cuenta con todos los datos, para esto se utilizó el siguiente código:

```scala
val dataD = aux.select("id","anio","mes","Provincias","Cantones","area","genero", "edad","estado_civil","nivel_de_instruccion","etnia","ingreso_laboral","condicion_actividad","sectorizacion","grupo_ocupacion", "rama_actividad","factor_expansion")

val numData = dataD.count().toDouble
```
### Métodos:
* Join: En primer lugar, se utiliza el método `.join()` con este método se pueden agregar las columnas de una tabla a otra. La estructura que se usa para este método, se escribe en primer lugar la tabla de la cual se van a traer los datos, seguido de la condición por la cual se van a agregar los datos (en este caso, donde los id sean iguales) y por último agregar el tipo de join, por así decirlo. Estos siguen la lógica de los join en SQL.
* Drop: El segundo método a utilizar es `.drop()`. Este método sirve para eliminar columnas de la tabla y las utilizamos en este caso debido a que cuando unimos las tablas, algunas se repetían y por lo tanto eran redundantes.
* Select: El método utilizado para pasar los datos de una tabla hasta la otra fue `.select()`, con este método se seleccionan las columnas con las que se va a trabajar, como no se utiliza otro método para filtrar dichos datos, toda la tabla se transfiere.
* Count: Para comprobar que se transfirieron todos los datos se utiliza el método `.count()` el cual va a contar cada una de las filas de la tabla. Mediante este método logramos comprobar que el número de filas existentes en la nueva tabla era igual al número de filas de la primera tabla.
* toDouble: Con este método se puede cambiar el tipo de dato a double. Este método fue utilizado para facilitar futuros cálculos o consultas.

## Revisión de Data:
Una vez terminada la depuración de datos, el siguiente paso a seguir fue el de realizar una pequeña revisión de algunas columnas con datos numéricos, para esto utilizamos un método nativo de spark, llamado summary como se puede ver en el siguiente código:
```scala
dataD.select("ingreso_laboral", "edad").summary().show()
```
### Métodos:
* Summary: Este es un método nativo de spark, el cual puede mostrar el conteo de datos existentes en cada columna, la media de datos, la desviación media, el menor dato existente, el mayor dato existente y los datos que conforman el 25, 50 y 75 por ciento de los datos.
* Show: Con este método se pueden visualizar los datos, ya que de otra forma solamente se muestra la estructura de los datos que se imprimieron y no la impresión.
## Outliers:
Después de realizar una pequeña revisión en las columnas "ingreso_laboral" y "edad" se decidió ver los datos más grandes en dichas columnas para comprobar si existen datos demasiado grandes que alteren los datos.
```scala
dataD.select("ingreso_laboral").groupBy("ingreso_laboral").count.sort($"ingreso_laboral".desc).show(5)
dataD.select("edad").groupBy("edad").count.sort($"edad".desc).show(5)
```
### Métodos:
* GroupBy: Con el método `.groupBy()` se agrupan todos los valores iguales que se encuentren.
* Sort: Para una mejor visualización de datos se puede utilizar el método `.sort()` el cual ordena los datos según una condición. En este caso se le pide que se los ordene según la columna con la que se está trabajando, en conjunto del método `.desc` para que estén ordenados de forma descendiente.

## Eliminar outliers:
Para eliminar los outliers, se debe en primer lugar obtener la desviación estándar, para esto se utiliza el siguiente código:
En primer lugar, se debe almacenar cada columna (en este caso ingreso_laboral y edad) en un dato.

```scala
val dfIngresoLaboral = dataD.where($"ingreso_laboral".isNotNull)
val dataAge = dataD.select("edad")
```
El segundo paso fue obtener la media y la desviación estándar, para esto se utilizó el siguiente código:
Para ingreso_laboral:

```scala
val avg = dfIngresoLaboral.select(mean("ingreso_laboral")).first()(0).asInstanceOf[Double]
val stvDesv = dfIngresoLaboral.select(stddev("ingreso_laboral")).first()(0).asInstanceOf[Double]
```
Para edad:

```scala
val avgAge = dataAge.select(mean("edad")).first()(0).asInstanceOf[Double]
val stddevAge = dataAge.select(stddev("edad")).first()(0).asInstanceOf[Double]
```
Una vez obtenida la media y la desviación estándar ya se pueden establecer los límites, es decir, el dato mayor y menor según el cual se van a filtrar los datos.
Para ingreso_laboral:

```scala
val inferior = avg -3* stvDesv
val superior = avg +3* stvDesv 
```
Para edad:

```scala
val lowerLimit = avgAge -3* stddevAge 
val higherLimit = avgAge +3* stddevAge 
```
Por último, ahora que se tienen los límites, se utiliza el siguiente código para filtrar los datos y obtener una media más real o correcta:
Para ingreso_laboral:

```scala
val ingresoLaboralSinOutliers = dfIngresoLaboral.where($"ingreso_laboral">inferior && $"ingreso_laboral" < superior)
ingresoLaboralSinOutliers.select($"ingreso_laboral").summary().show()
val avgCorrecto = ingresoLaboralSinOutliers.select($"ingreso_laboral").summary("mean")
avgCorrecto.show
```
Para edad:

```scala
val dataAgesOutLimits = dataAge.where($"edad"> lowerLimit && $"edad"< higherLimit)
dataAgesOutLimits.select($"edad").summary().show()
```
### Métodos:
* Where: Este método sirve para filtrar los datos según una condición, como, por ejemplo, si se utiliza el método `.isNotNull` se pueden obtener solamente los datos que no sean nulos.
* Mean: Con este método se puede obtener la media de la columna especificada.
* First: El método `.first()()` se utiliza para obtener el primer elemento del dataset.
* AsInstanceOf: `asInstanceOf[]` se puede utilizar para establecer el tipo de dato que se contendrá, en este caso `Double`.

## Promedio de ingreso_laboral por cada provincia
En la primera consulta se obtuvo el promedio del ingreso laboral dividido en cada provincia, es decir, cuanto ganan en promedio los habitantes de cada una de las provincias del Ecuador.

```scala
display(dataD.groupBy("provincia").agg(avg("ingreso_laboral")))
```
Para esta consulta se utilizo el método `.groupBy()` para agrupar los datos por provincia para luego utilizar el método `.agg()` para poder utilizar de mejor manera el metodo `avg()` y obtener el promedio el ingreso laboral.
### Métodos:
* Display: Con este método se puede ver una tabla o el resultado de una consulta como una gráfica de datos.
* Agg: Con el método `.agg()` se le puede agregar o aplicar una función o método a otra, por ejemplo, en el código utilizado para la consulta uno se utiliza `.agg()` para poder aplicar el método `.alias()` a el método `.count()`.

## Sumatoria total de ingreso laboral por cada provincia
La segunda consulta se planteó de manera similar a la anterior pero a diferencia de calcular el promedio se necesitaba la sumatoria total por lo cual primero se agrupó las provincias con el método `.groupBy()` y luego se utilizó la función `.sum()` para obtener los resultados solicitados.

```scala
display(dataD.groupBy("provincia").sum("ingreso_laboral"))
```

## Distribución de etnias
Para la tercera consulta se solicitaba el porcentaje de cada una de las etnias del Ecuador, por lo que se separo la data según la etnia con el método `.where()`, para después contar el número de personas encuestadas pertenecientes a esa etnia especificada en el where. Finalmente el resultado obtenido se dividió por el total de encuestados y se multiplicó por 100 para obtener el porcentaje de cada una de las etnias.

```scala
val pIndigena = (dataD.where($"etnia" === "1 - Indígena").count / dataD.count.toDouble)*100
val pAfroecuatoriano = (dataD.where($"etnia" === "2 - Afroecuatoriano").count / dataD.count.toDouble)*100
val pNegro = (dataD.where($"etnia" === "3 - Negro").count / dataD.count.toDouble)*100
val pMulato = (dataD.where($"etnia" === "4 - Mulato").count / dataD.count.toDouble)*100
val pMontubio = (dataD.where($"etnia" === "5 - Montubio").count / dataD.count.toDouble)*100
val pMestizo = (dataD.where($"etnia" === "6 - Mestizo").count / dataD.count.toDouble)*100
val pBlanco = (dataD.where($"etnia" === "7 - Blanco").count / dataD.count.toDouble)*100
val pOtro = (dataD.where($"etnia" === "8 - Otro").count / dataD.count.toDouble)*100
```

## Etnia que genera más ingresos a través de los años 
Para el desarrollo de la cuarta consulta se necesito realizar la siguiente linea de código 
```scala
display(dataD.groupBy("etnia").pivot("anio").sum("ingreso_laboral"))
```
Esta consulta inicia con un `.groupBy()` para poder agrupar la información en las diferentes etnias registradas, posteriormente se realiza un pivote con el comando `.pivot()` para así comparar la información con la columna año, finalmente se suma los datos adjuntados en la columna `ingreso_laboral` mediante la operación `.sum()`.

## Etnia distribuida por nivel de instrucción
Seguidamente se realizo esta quinta consulta para comprobar el nivel de efecto que tiene la columna `nivel_de_instruccion` en la anterior consulta
```Scala
display(dataD.groupBy("nivel_de_instruccion").pivot("etnia").count())
```
Como la consulta anterior esta comienza con un `.groupBy()` con el fin de agrupar la información según los diferentes niveles de instrucción registrados. Seguidadmente, se realiza un pivote con `.pivot()` para poder dividir los datos por etnia, finalemente se emplea el método `.count() ` para que así solo cuente el número de registros.

## Etnia distribuida por genero y nivel de instrucción
Siguiendo con el hilo de la investigación, la sexta consulta se enfoca en conocer la distribución de género por cada etnia según su nivel de instrucción 

```scala
display(dataD.groupBy("genero", "anio").pivot("etnia").count().sort($"anio"))
```
El codigo comienza con un `.groupBy()`, para poder agrupar la información según género y anio, de esta manera se generará un total de 8 grupos (el producto de del número de valores únicos de las dos columnas). Luego, se realiza un pivote con `.pivot()` para distribuir la información de los grupos previamente realizados por la columna etnia. Seguidamente se emplea `.count()` para que solo cuente los registros. Finalmente se realiza un `.sort()` con la finalidad de organizar la información por la columna anio 
 
## Estado civil distribuido por genero
En la septima consulta se decidio mostrar el estado civil de los hombres y mujeres que participaron en la encuesta.
```scala
display(dataD.groupBy("genero").pivot("estado_civil").count)
```
En primer lugar se utilizo `.groupBy()` para agrupar todos los datos por el genero para luego utilizar `.pivot()` y agruparlos nuevamente, pero, esta vez por el estado civil. Por último, se utiliza ´.count()´ para contar cada uno de los datos obtenidos.

## Estado civil distrivuido por provincias
Para la octava consulta se obtuvo el conteo del estado civil de cada una de las provincias del Ecuador.
```scala
display(dataD.groupBy("provincia").pivot("estado_civil").count.sort(asc("provincia")))
```
Se utilizó `.groupBy()` para agrupar cada uno de los datos por provincia, luego se utilizó `.pivot()` para agrupar los datos una vez mas pero esta vez por el estado civil de las personas, se cuenta los datos y se utiliza `.sort()` para ordenar los datos por provincia.

## Nivel de ingresos por estado civil en la provincia de loja
En la última consulta se obtuvo el promedio de ingresos por cada categoria de estado civil, pero solamente de los datos de Loja.
```scala
display(dataD.filter("provincia = 11").groupBy("estado_civil").avg("ingreso_laboral").sort(desc("avg(ingreso_laboral)")))
```
En primer lugar se utiliza `.filter()` para obtener los datos, solamente de las personas de Loja, luego se utiliza `.gropuBy()` para agrupar los datos por estado civil, luego se utiliza `.avg()` para obtener el promedio de ingresos para finalmente utilizar `.sort()` para ordenar los datos obtenidos.