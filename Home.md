# Trabajo académico final: Genera una aplicación de Inteligencia Artificial que use librerías de software libre a través de herramientas colaborativas
## Tema: Modelo de IA basado en regresión para la predicción de precios del café según su calidad, geografía y productor

### Introducción

El presente trabajo académico final realiza el desarrollo de un modelo de IA del tipo regresión para predecir los precios del café que puede obtener según su calidad, geografía y productor. Este trabajo final pone a prueba todos los conocimientos adquiridos a los largo del curso de Herramientas de IA e incorpora investigación propia acerca del tema elegido.

La implementación sigue el proceso estándar que tienen otros proyectos de implementación de modelos de IA, el cual es: adquisición de datasets, depuración y manejo de los datos, declaración del modelo de IA escogido, entrenamiento y evaluación del modelo, y a esto se añaden gráficas para la interpretación de la información tratada.

### Marco Teórico

**1. Pandas**

Librería de software de código abierto basada en python especializada en el manejo y análisis de estructuras de datos. Su base es la estructura de datos DataFrame, diseñada para el manejo de datos tabulares y estadísticos. Los datos que se almacenan en un DataFrame pueden ser numéricos, textuales o categóricos. Cada columna representa valores de una variable y cada fila contiene un conjunto de valores correspondientes a dichas variables. Su API para Python proporciona herramientas para procesar conjuntos de datos sin procesar o desordenados y convertilos en formatos limpios y estructurados, listos
para el análisis. Es componente fundamental de alto nivel para el análisis de datos prácticos (teóricos) y reales en Python.

Permite leer y escribir ficheros en formatos Excel, CSV, HDF5 y SQL. Brinda métodos para dividir, reordenar y combinar un conjunto de datos. Manejo sencillo de datos faltantes representados como NaN, NA o NaT. Alineación de datos automática y explícita.

<img width="603" height="193" alt="image" src="https://github.com/user-attachments/assets/5ed0cd03-caab-4df2-b209-0aaaa2e1fe9a" />

Compatible con sistemas operativos Microsoft Windows, macOS y Linux Ubuntu. Su instalación puede ser con varias herramientas de gestión de paquetes como pip o Anaconda. Requiere una versión de Python mayor o igual a 3.11.

**2. Scikit-learn**

Es una librería de código abierto utilizada para el aprendizaje de máquina el cual soporta los tipos de aprendizajes supervisados y no supervisados. Es un módulo de Python para aprendizaje automático, construido sobre SciPy, NumPy, Matplotlib y distribuido bajo la licencia BSD de 3 cláusulas. Proporciona diversas herramientas para el ajuste de modelos, preprocesamiento de datos, selección de modelos, evaluación de modelos, etc.

Incluye módulos esenciales para clasificación y regresión, **modelo supervisado**. Facilita los procesos de agrupamiento y reducción de dimensionalidad, **modelo no supervisado**. Posee un sólido conjunto de redes neuronales preentrenadas para un procesamiento de datos de forma rápida y eficaz para aprendizaje supervisado. Proporciona docenas de algoritmos y modelos de aprendizaje automático integrados los cuales se denominan “estimadores”. Cada estimador puede ajustarse a ciertos datos utilizando el método “fit”. 

<img width="645" height="381" alt="image" src="https://github.com/user-attachments/assets/239074bc-cdf5-4366-b9ec-7b0efa05ffbd" />

Simplifica el proceso de preparación de datos mediante herramientas integradas como: división de datos, escalado de características, selección de funciones y extracción de características.

**3. SQlite3**

Es una librería escrita en C la cual provee una base de datos ligera que no requiere de un servidor aparte y se puede acceder a dicha base por medio de una variación no estandarizada del lenguaje de consultas propios de SQL. Una funcionalidad que otorga esta librería es que permite prototipar una aplicación usando SQLite y luego hacer la transferencia del código a una base de datos más grande y compleja como PostgreSQL.

Su funcionamiento se basa en la creación de una nueva base de datos para posterior abrir una conexión hacia dicha base. En este punto se tiene la facilidad de que si no existe la base de datos que estamos intentando conectarnos, la librería la crea como una base nueva en el directorio especificado. Para la ejecución de sentencias y consultas SQL, se requiere del uso de un cursor. Mediante dicho cursos y haciendo uso de sus subprocesos u opciones podemos crear la tabla y manejarla.

<img width="381" height="276" alt="image" src="https://github.com/user-attachments/assets/e2a8bd0b-ca0a-4448-a3c1-68d80aef11c9" />


**4. Matplotlib**

Es una librería de Python que se utiliza para la creación de gráficas estáticas, interactivas y animadas desde datos. Provee funciones de “plotting” flexibles y personalizables los cuales ayudan al usuario a entender patrones de datos, tendencias y relaciones efectivas. Permite crear y personalizar varios tipos de gráficas de análisis estadísticos, entre ellos se tiene: diagrama de barras, de sectores, de cajas y bigotes, de violín, de dispersión o puntos, de líneas, de áreas, de contorno, mapas de calor, histogramas, etc. La visualización de datos es una habilidad esencial para todos los analistas de datos y Matplotlib se considera como una de las librerías más populares para crear visualizaciones.

<img width="758" height="376" alt="image" src="https://github.com/user-attachments/assets/65b0ac27-7503-48d8-aa3b-11ba27ab0674" />

La capa de scripting de Matplotlib supone dos APIS: una mediante pyplot la cual consiste en una jerarquía de objetos de código de Python encabezada por
matplotlib.pyplot. La otra API se trata de un conjunto de objetos que se pueden ensamblar con mayor flexibilidad que pyplot.

**5. Bokeh**

Es un robusto framework de Python utilizado para la creación de infografías interactivas de alta calidad. Posee la capacidad de realizar gráficos complejos como gráficos de burbujas, diagrama de cajas y gráficas con barras de error. Ofrece una potente interfaz de gráficos gracias a su módulo plotting que permite a los usuarios crear una amplia gama de visualizaciones de datos interactivos. Su flexibilidad se extiende a la gestión del diseño donde varios módulos facilitan la organización de múltiples gráficos sin problemas.

<img width="1503" height="500" alt="image" src="https://github.com/user-attachments/assets/3dad1f37-302a-474d-aad7-0e829c6913c9" />

Es adecuado para trabajos de ciencias de datos y visualización gracias a su amplia gama de estilos de trazado, la cual incluye gráficos de líneas, gráficos de barras, gráficos de dispersión, diagrama de cajas, gráficos de burbujas y gráficos de barras de error, entre otras. Permite al usuario modificar elementos del trazado como colores, etiquetas y leyendas para mejorar la producción de las visualizaciones.

**6. PgyWalker**

Es una potente herramientas de visualización de datos que permite explorar, analizar e interactuar con los datos directamente desde Jupyter Notebook. S funcionalidad se enfoca en convertir dataframes en representaciones visuales interactivas y crear gráficos fácilmente sin necesidad de programación compleja.

Está diseñado con un fuerte enfoque en el rendimiento, simplicidad y en la experiencia del usuario. Cuenta con funciones como gráficos interactivos, construcción de gráficas mediante arrastrar y soltar los ejes (valores) e integración perfecta de dataframes, así mismo, proporciona todo lo necesario para analizar y visualizar datos de manera eficiente, intuitiva y clara.

<img width="1320" height="714" alt="image" src="https://github.com/user-attachments/assets/bcc9d95e-5bcb-4b4a-963a-ccd5ed3d89fa" />

**7. Jupyter Notebook**

Esta plataforma se ejecuta de forma local y provee todo un entorno web de trabajo para el desarrollo de códigos de programación y scripts en diferentes lenguajes como Python, R o Scala, a través de notebooks que combinan distintos elementos como textos, imágenes, ecuaciones, entre otros, lo cual lo vuelve interactivo para el usuario. Integra toda una serie de herramientas modernas que permiten a los usuarios colaborar, publicar y revisar sus proyectos en flujos como lo presenta GitHub.

Dentro de un mismo archivo de Jupyter se usa siempre el mismo kernel, lo que quiere decir que se puede escribir cualquier número de bloques de código en el archivo y que entre los mismos compartan el mismo flujo de ejecución. Otra característica que se puede realizar, es trabajar con consolas de
códigos, las cuales permiten escribir y ejecutar líneas de códigos en un lenguaje de programación en modo interactivo. Adicional, se ofrece también la opción de abrir terminales de línea de comandos que se ejecutan dentro del sistema operativo en donde se encuentra instalada la
aplicación.

Dentro de las actividades que realizan los desarrolladores, se encuentra el modo de trabajo por medio de entornos virtuales, dado que les permite gestionar dependencias de manera autónoma para cada proyecto, es decir, trabajar con versiones diferentes. Los proyectos y notebooks creados pueden compartirse fácilmente con otros usuarios, esto permite que los equipos de desarrolladores trabajen juntos, revisen resultados o repliquen experimentos sin complicación alguna.

<img width="1385" height="650" alt="image" src="https://github.com/user-attachments/assets/1efc0afc-7157-476c-a04f-683c32ae05de" />

### Descripción de los datasets utilizados

**1. Dataset .csv**

Se descargó de Kaggle el dataset en formato .csv la cual contiene las puntuaciones de cada atributo que forma el perfil sensorial del café. El dataset original "arabica_data_cleaned.csv" descargado del link: https://www.kaggle.com/datasets/volpatto/coffee-quality-database-from-cqi contiene alrededor de 1300 registros, pero para fines de este trabajo, se modificó de tal manera que llegue a los 5000 registros, datos con los que se entrenará al modelo de IA.

De este dataset se hará uso de las columnas: Arome, Flavor, Aftertaste, Acidity, Body, Balance, Uniformity, Clean.Cup, Sweetness, Cupper.Points, Total.Cup.Points. Estos datos servirán para clasificar a cada muestra de café (registro) en los tipos de calidad según su puntaje: Excepcional, Excelente, Bueno, No es especialidad. Cane mencionar que esta clasificación se hará por medio de código y con uso de Pandas.

**2. Dataset SQL**

Se escribirá un script que genere un dataset de 5000 registros en formato de tabla de base de datos SQL con el uso de SQLite3. Dicho dataset constará de las siguientes columnas: Region, Altitude, Productor, Price. La descripción detallada del código implementado para este script estará disponible en el notebook correspondiente.    

### Descripción de la construcción del script generador de la base de datos

Se crea el entorno virtual dentro de la carpeta TAFE_Yugsi_Sebastian, en este caso se especifica la versión 3.11 de python dado que esta versión presenta menos incompatibilidades con librerías a utilizar. Así mismo, se activa el entorno para empezar con la instalación de jupyterlab:

<img width="1471" height="287" alt="image" src="https://github.com/user-attachments/assets/60374897-c723-40d8-a911-1fbc0b285c2f" />

<img width="997" height="494" alt="image" src="https://github.com/user-attachments/assets/a60caf29-74bd-406c-b2bf-a0f3ec366fe9" />

Se realiza la ejecución de jupyterlab:

<img width="1458" height="678" alt="image" src="https://github.com/user-attachments/assets/38c3a3f4-efde-4b3a-acaa-7f09a0889079" />

<img width="1916" height="965" alt="image" src="https://github.com/user-attachments/assets/532e7113-65a2-4cfb-b1fe-cd35587faffb" />

Dentro del entorno de juýterlab, se añade la carpeta "data" donde se almacenarán los datasets (.csv y SQL) para el entrenamiento y evaluación del modelo. Se añade el dataset "arabica_data_cleaned.csv":

<img width="512" height="196" alt="image" src="https://github.com/user-attachments/assets/b8ffc4d8-85ea-4b64-94d7-0d3b6af111fe" />

<img width="507" height="202" alt="image" src="https://github.com/user-attachments/assets/ebe93f2f-114a-4866-b11c-eec3231a29e9" />

Se continua con la elaboración de un script/notebook que genere el dataset en formato de tabla de base de datos SQL. La descripción de cada bloque dentro del script que crea la base de datos, se encuentra en el notebook adjunto en el repositorio. Básicamente el script genera una tabla de base de datos con sqlit3, la estructura consiste en columnas denominadas Region, Altitude, Productor, Price y 5000 registros (filas). Estos datos son enteramente aleatorios y solo cumplen con los requisitos del presente trabajo.

<img width="1804" height="798" alt="image" src="https://github.com/user-attachments/assets/163bc780-ce4a-421b-8cdd-4bca6b3bea8a" />

<img width="1910" height="830" alt="image" src="https://github.com/user-attachments/assets/aec1722c-273d-4ade-bd09-7cd4f787e95a" />

<img width="1872" height="636" alt="image" src="https://github.com/user-attachments/assets/71203735-dbb4-4675-8c9c-bd74937d51bd" />

<img width="1827" height="403" alt="image" src="https://github.com/user-attachments/assets/ff2b979d-cdfd-4de4-b445-1621a0e1d393" />

### Descripción del trabajo realizado

Una vez que se cuenta con los datasets, en este caso de tipo .csv y .sqlite, y definida la finalidad que va a cumplir el modelo de IA la cual, para este trabajo es la predicción de precios de café según la calidad y atributos que se analizan en la cata del café, se procede con el desarrollo del código correspondiente en un notebook de JupyterLab.

**1. Importación de librerías y módulos**

Para la importación de librerías y módulos necesarios para este proyecto, se crea un archivo "requeriments.txt" donde se encuentran los siguientes:

<img width="1509" height="322" alt="image" src="https://github.com/user-attachments/assets/a288f871-68e0-414e-b3da-8e05b85880cb" />

Así mismo, se pueden instalar estas librerías y módulos directamente en las celdas del notebook: (En la siguiente imagen se instalan las librerías directamente en el notebook y las advertencias mostradas es únicamente por la disponibilidad de una nueva versión del comando pip, lo cual no afecta a la instalación realizada)

<img width="735" height="649" alt="image" src="https://github.com/user-attachments/assets/2f0eee54-1895-4e77-8cc5-5544cf35fd9e" />

Luego de la instalación, se procede con la importación de módulos y funciones que se van a utilizar a lo largo del proyecto:

<img width="554" height="308" alt="image" src="https://github.com/user-attachments/assets/87600e1c-2a2b-479c-aa93-cb05d1d69b7f" />

**2. Carga de datasets (csv + sqlite) y manejo de datos**

Dentro de nuestro ambiente se creó la carpeta "data" donde residen los datasets tanto .csv como .sqlite, desde allí y con el uso de las funcionalidades de Pandas, se crean los dataframes df_csv y df_sql para posterior manejo de datos.

<img width="525" height="242" alt="image" src="https://github.com/user-attachments/assets/a7e0e789-9aba-45ec-abe9-9ea5cbf1dd11" />

Como se puede ver en la imagen anterior, los datasets cuentan con 5000 registros (filas) y 44 columnas para el caso del dataset csv y 5 columnas para el caso del dataset sqlite.

Por fines pertinentes del tema de este trabajo, se realiza la definición de una función de "calidad" que servirá para categorizar las 5000 muestras de café según el puntaje total de cata que tenga. Las categorías son: "Excepcional" para las muestras con puntaje mayor o igual a 90, "Excelente" para puntajes mayor o igual a 85, "Bueno" para puntajes mayor o igual a 80 puntos y por último "Comercial" para puntajes menores a los antes descritos:

<img width="297" height="277" alt="image" src="https://github.com/user-attachments/assets/e7f8d320-bb33-463c-9f7b-1d7d44bf18ff" />

Cabe mencionar que esta clasificación SI se realiza en la práctica de cata de cafés. Los expertos catadores puntúan a cada muestra (registro) por cada atributo que compone el perfil del café, de entre los cuales tenemos: aroma, grafancia, acidez, persistencia, etc., todos estos valores puntuados se suman y se obtiene el puntaje total, cuyo valor será relevante para este trabajo.

Se copia el dataset sqlite df_sql, denominando al nuevo dataset df_final, ya que aquí se irán añadiendo columnas, como la columna "Total.Cup.Points" perteneciente al dataset csv, esto con el fin de ingresar dichos valores a la función antes definida "calidad", con esto clasificamos la calidad del café a cada muestra según el puntaje obtenido.

<img width="171" height="35" alt="image" src="https://github.com/user-attachments/assets/5b4d258a-bd07-49e7-b51d-48fe49acb9cf" />

<img width="820" height="88" alt="image" src="https://github.com/user-attachments/assets/e8597b32-a5c0-41cc-9c86-246219c63602" />

Posterior a ello, se realiza el cálculo del precio final de cada muestra en base al precio referencial que se tiene en el dataset sqlite sumando este valor al mapeo realizado de la calidad de cada muestra y añadiendo un proporcional por la altitud en la que el café fué plantado.

<img width="1060" height="88" alt="image" src="https://github.com/user-attachments/assets/876ff5dd-a189-4a40-9972-0dcd5de14fe4" />

Dado que este cálculo es completamente lineal y predecible, se añade ruido a los datos de precio final para que el modelo no adquiera una precisión muy cercana a 1 "ideal". En el campo del desarrollo de modelos de IA, una precisión de "1" o del 100% o muy cercana a dicho valor, resulta en un modelo sobre ajustado, no real, o que memorizó valores sin haber aprendido patrones. Además, dentro del contexto del café, este ruido podría simular otros factores que pueden influir en el precio final del café, como costos de transporte, el clima al que se plantó el café, entre otros.

<img width="875" height="76" alt="image" src="https://github.com/user-attachments/assets/f556be14-507b-4d05-bbce-1d8709f07db8" />

Antes de pasar a la división de datos para entrenamiento y evaluación del modelo, nos aseguramos que no existen valores nulos o campos vacíos en el dataset final, de ser así, los eliminamos:

<img width="498" height="150" alt="image" src="https://github.com/user-attachments/assets/84af6b42-1c1f-4dd9-9f99-36cedc01940c" />

A continuación, preparamos los datos mapeando aquellas columnas que contienen valores de tipo string, en este caso, serías las columnas "Quality", "Region", "Productor", creando así nuevas columnas añadidas al dataframe final "df_final": "Quality_map", "Productor_map" y "Region_map". Este mapeo servirá para involucrar a las columnas que contienen valores de tipo string pero que representan factores importamtes al momento de predecir el precio del café, ya que el precio podría variar según la provincia en donde fue cultivada la planta de café, así también el renombre del productor y la clasificación de calidad que tuvo la muestra después de la cata. Una vez culminado el manejo del dataframe final, se procede a exportar en formato csv con herramientas de Pandas. 

<img width="1044" height="445" alt="image" src="https://github.com/user-attachments/assets/331d9be6-55f4-4610-803c-7b694c7d2aae" />

Una vez realizado el mapeo, se define el dataframe X quitando las columnas que contienen la información en formato string: "Region", "Productor", "Quality", además de quitar "Precio_final" dado que esta columna es nuestro objetivo, es decir nuestra "y". 

<img width="943" height="106" alt="image" src="https://github.com/user-attachments/assets/14c521b3-4b2d-4fe9-a568-c308fbec6e94" />

En seguida, se dividen los datos para "train" y "test", en este punto se define la regla 20% de los datos para evaluar el modelo (test) y 80% de los datos para el entrenamiento del modelo (train).

<img width="990" height="227" alt="image" src="https://github.com/user-attachments/assets/18421656-98f9-422d-a8ca-24044dde6067" />

**3. Modelo de IA, predicción y evaluación**

En este punto, con los datos ya divididos, se define el modelo de aprendizaje automático elegido el cual es "RandomForestRegressor", dado que al tratarse de la predicción de precios que prácticamente se traduce a predicción de números continuos, el modelo de regresión es el más adecuado. Luego de la definición, se continúa con el entrenamiento del modelo:

<img width="345" height="177" alt="image" src="https://github.com/user-attachments/assets/561c36bc-6e44-4e7b-ae23-d0edb8272bae" />

Con el modelo definido y entrenado, se realiza la predicción correspondiente. Adicional, se imprime el valor de la precisión obtenida, la cual en esta iteración da como resultado 0.9511 aproximadamente.

<img width="388" height="181" alt="image" src="https://github.com/user-attachments/assets/a3a54367-6144-4ebf-b4b2-7e2695d2f674" />

**4. Gráficas**

Para este apartado, se hace uso de 3 librerías para la elaboración de gráficas, las cuales se definieron en el marco teórico del presente trabajo: matplotlib, bokeh y pgywalker.

**Distribución de precios del café**

Para esta gráfica se hio uso de la librería matplotlib en su función para crear histogramas:

<img width="581" height="273" alt="image" src="https://github.com/user-attachments/assets/b18f7d34-aa0d-43da-b13e-871a5ad33983" />

<img width="1084" height="495" alt="image" src="https://github.com/user-attachments/assets/cd502e61-f047-44a0-acb8-a66804e124dd" />

Como se muestra en la imagen anterior, los precios del café se concentran en su mayoría entre $7 a $11 aproximadamente, así mismo se puede ver la forma similar entre ambos histogramas, dado que a la izquierda se tiene la distribución de los precios reales y a la derecha la distribución de los precios predichos a través del modelo. Las figuras se asemejan dada la precisión de 0.9511 aproximadamente.

**Precisión del modelo**

Para esta gráfica de precisión del modelo a través de los valores reales y los valores predichos, se hace uso igualmente de matplotlib en su función de scatter para elaborar una gráfica de dispersión o de puntos, esto con el fin de visualizar la tendencia de los puntos predichos hacia el valor real:

<img width="704" height="304" alt="image" src="https://github.com/user-attachments/assets/cf755e07-a634-45f4-b7db-2fa1371c991e" />

<img width="742" height="565" alt="image" src="https://github.com/user-attachments/assets/d7d07750-a0a1-491c-88b8-6471670d4378" />

En la imagen anterior se puede observar cómo los puntos rojos que representan las predicciones realizadas, tratan de acercase al valor real de los precios, no se evidencia mucha dispersión entre los valores predichos con los reales dada la precisión aproximada del 95% calculada anteriormente.

**Precio del café por provincia**

Para esta gráfica se hace uso de la librería Bokeh en su función de "hbar" es decir, para la creación de barras horizontales. Esta gráfica tiene el fin de proyectar la tendencia de los precios del café por cada provincia, esto en forma promedio.

<img width="842" height="369" alt="image" src="https://github.com/user-attachments/assets/0c3549d2-6e48-42bb-99ef-1118e3c02bc8" />

<img width="902" height="511" alt="image" src="https://github.com/user-attachments/assets/937aee6c-dcff-4a75-99ab-54f63c92686f" />

Lo que la gráfica muestra es que, en promedio, el café sobrepasa el precio de los $10 en todas las provincias, pero solo el café de Sucumbíos, Orellana y El Oro llegan a sobrepasar los $12, por lo que en estas provincias existen mayores muestras de café que llegan a ser "excepcional" o considerado también de especialidad y mayor cantidad de cafés con categoría de excelente. Traducido en términos de cata, estas 3 provincias obtuvieron mayores puntuaciones totales.

**Calidad del café**

Esta gráfica construida en forma de pastel, se hace uso nuevamente de bokeh, con el fin de obtener la visualización de la proporción de la calidad de café de todas las muestras tomadas.

<img width="705" height="696" alt="image" src="https://github.com/user-attachments/assets/4e9ef321-b762-4021-973e-3b184ff39b6d" />

<img width="655" height="715" alt="image" src="https://github.com/user-attachments/assets/facc34d3-e5df-4332-9262-b33612f64cfe" />

Lo que transmite esta gráfica es que de todas las muestras la mayor parte fueron consideradas "Bueno", luego predomina el café considerado "Comercial" el cual tiene la puntuación más baja dentro de la cata de café, posterior se tiene a la categoría "Excelente" y solo 3 muestras fueron consideradas "Excepcional" por lo que no se logra distinguir en el diagrama de pastel, pero si en la tabla inferior.

"Gráfica interactiva con PgyWalker"

Para utilizar pgywalker para la elaboración de una gráfica tipo PowerBI la cual es además interactiva, se debe garantizar que los datos sean enteros, flotantes o tipo string, en este caso, se tenía datos de tipo "str" lo cual estaba dando errores al momento de ejecutar pgywalker. Así mismo, se ejecuta la extensión correspondiente para el uso de widgets lo cual permitirá visualizar correctamente la gráfica interactiva.

<img width="702" height="135" alt="image" src="https://github.com/user-attachments/assets/d1967933-9c54-438c-ae57-8768c0ca3378" />
 
Se ejecuta pgywalker haciendo uso de HTML para la correcta visualización:

<img width="1021" height="134" alt="image" src="https://github.com/user-attachments/assets/370ba219-4121-4d60-a9c2-39f4d9d74e86" />

Se eligen los ejes para obtener las gráficas correspondientes, en este caso se elige para el eje X a "Region" y "Quality" y como eje Y "Precio_final":

<img width="1275" height="659" alt="image" src="https://github.com/user-attachments/assets/644761ef-9736-42e0-a079-f7d337656d41" />

<img width="1066" height="419" alt="image" src="https://github.com/user-attachments/assets/5938973a-cbad-409c-b1e3-3fae117f078c" />

La gráfica anterior muestra el precio promedio que tiene el café según su calidad y en cada una de las provincias trabajadas. Se observa que en la provincia del El Oro y Sucumbíos existen las variedades que obtuvieron la categoría de "Excepcional". Las demás provincias mantienen valores similares en cada categoría de calidad.

### Conclusiones

Según los datasets con los que se realizó este proyecto, se evidencia que en la provincia de El Oro y Sucumbíos existen muestras de café que llegan a considerarse de especialidad por entrar a la categoría de "Excepcional", lo que llega a traducirse en mayor costo en el mercado. Sin embargo, los precios no dependen únicamente de la provincia dónde se plantó el café, ni de la categoría a la que pertenece (aunque tengan gran influencia en los precios a la venta) sino también de otros factores como la altitud en la que se cultivó la planta, el productor que provee la matería prima con su precio referencial. En la práctica, existen otros factores los cuales están fuera del alcance del proyecto.

De las 5000 muestras de café, 3596 fueron catalogadas como "Bueno" es decir una calidad intermedia, seguida de 1086 muestras catalogadas como "Comercial", las cuales a su vez presentan las menores puntuaciones y los menores precios en todas las provincias. Sigue la categoría "Excelente" con 315 muestras que obtuvieron esta denominación y, por último, solo 3 muestras que llegaron a considerarse de especialidad por llegar a la categoría de "Excepcional".

El modelo de regresión "Random Forest Regressor" fue capaz de alcanzar una precisión aproximada del 95% para la predicción de los precios que puede llegar a tener el café dependiendo de los diferentes parámetros tratados en este proyecto. Para que los datos no fueran del todo predecibles que alcancen precisiones próximos al 100%, y tratando de representar los otros factores, se añadió ruido a los precios finales reales.

El uso de gráficas permitieron interpretar las relaciones que existen entre los diferentes factores que influyen en el precio del café, así como también, visualizar cómo las predicciones tratan de acercarse a los valores reales.

### Referencias

6 ventajas esenciales de la biblioteca Pandas: ¿Por qué son populares las bibliotecas Pandas de Python? - DataFlair. (s/f). Recuperado el 29 de mayo de 2026, de https://dataflair.training/blogs/advantages-of-python-pandas/

La librería Pandas | Aprende con Alf. (s/f). Recuperado el 29 de mayo de 2026, de https://aprendeconalf.es/docencia/python/manual/pandas/#

¿Qué es Pandas y por qué es importante? | Glosario de NVIDIA. (s/f). Recuperado el 29 de mayo de 2026, de https://www.nvidia.com/en-us/glossary/pandas-python/

Getting Started — scikit-learn 1.8.0 documentation. (s/f). Recuperado el 29 de mayo de 2026, de https://scikit-learn.org/stable/getting_started.html

What is Scikit-Learn (Sklearn)? | IBM. (s/f). Recuperado el 29 de mayo de 2026, de https://www.ibm.com/think/topics/scikit-learn

What is python scikit library? - GeeksforGeeks. (s/f). Recuperado el 29 de mayo de 2026, de https://www.geeksforgeeks.org/machine-learning/what-is-python-scikit-library/

sqlite3 — DB-API 2.0 interfaz para bases de datos SQLite — documentación de Python - 3.14.5. (s/f). Recuperado el 28 de mayo de 2026, de https://docs.python.org/es/3.14/library/sqlite3.html

Introduction to Matplotlib - GeeksforGeeks. (s/f). Recuperado el 29 de mayo de 2026, de https://www.geeksforgeeks.org/python/python-introduction-matplotlib/

La librería Matplotlib | Aprende con Alf. (s/f). Recuperado el 29 de mayo de 2026, de https://aprendeconalf.es/docencia/python/manual/matplotlib/

Introduction to Plotting with Matplotlib in Python | DataCamp. (s/f). Recuperado el 29 de mayo de 2026, de https://www.datacamp.com/tutorial/matplotlib-tutorial-python

Bokeh Python (Cómo Funciona para Desarrolladores). (s/f). Recuperado el 29 de mayo de 2026, de https://ironpdf.com/es/python/blog/python-help/bokeh-python/

Bokeh Python (Cómo Funciona para Desarrolladores). (s/f). Recuperado el 29 de mayo de 2026, de https://ironpdf.com/es/python/blog/python-help/bokeh-python/

Inicio - PyGWalker. (s/f). Recuperado el 29 de mayo de 2026, de https://pygwalker.com/

【JupyterLab: Qué es y Cómo funciona (2026)】. (s/f). Recuperado el 29 de mayo de 2026, de https://www.ebiseducation.com/jupyterlab-que-es-y-como funciona#colaboracionmas-sencillanbsp

Project Jupyter | Home. (s/f). Recuperado el 29 de mayo de 2026, de https://jupyter.org/
