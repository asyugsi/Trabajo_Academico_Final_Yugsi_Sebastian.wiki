# Trabajo académico final: Genera una aplicación de Inteligencia Artificial que use librerías de software libre a través de herramientas colaborativas
## Tema: IA para la predicción de precios del café según su calidad

### Introducción

El presente trabajo académico final realiza el desarrollo de un modelo de IA del tipo regresión para predecir los precios del café que puede obtener según su calidad. 

### Marco Teórico

**1. Pandas**


**2. Scikit-learn**


**3. SQlite3**


**4. Matplotlib**


**5. Bokeh**


**6. PyWalker**


### Descripción de los datasets utilizados

**1. Dataset .csv**

Se descargó de Kaggle el dataset en formato .csv la cual contiene las puntuaciones de cada atributo que forma el perfil sensorial del café. El dataset original "arabica_data_cleaned.csv" descargado del link: https://www.kaggle.com/datasets/volpatto/coffee-quality-database-from-cqi contiene alrededor de 1300 registros, pero para fines de este trabajo, se modificó de tal manera que llegue a los 5000 registros, datos con los que se entrenará al modelo de IA.

De este dataset se hará uso de las columnas: Arome, Flavor, Aftertaste, Acidity, Body, Balance, Uniformity, Clean.Cup, Sweetness, Cupper.Points, Total.Cup.Points. Estos datos servirán para clasificar a cada muestra de café (registro) en los tipos de calidad según su puntaje: Excepcional, Excelente, Bueno, No es especialidad. Cane mencionar que esta clasificación se hará por medio de código y con uso de Pandas.

**2. Dataset SQL**

Se escribirá un script que genere un dataset de 5000 registros en formato de tabla de base de datos SQL con el uso de SQLite3. Dicho dataset constará de las siguientes columnas: Region, Altitude, Productor, Price. La descripción detallada del código implementado para este script estará disponible en el notebook correspondiente.    

Se crea el entorno virtual dentro de la carpeta TAFE_Yugsi_Sebastian, en este caso se especifica la versión 3.11 de python dado que esta versión presenta menos incompatibilidades con librerías a utilizar. Así mismo, se activa el entorno para empezar con la instalación de jupyterlab:

<img width="1471" height="287" alt="image" src="https://github.com/user-attachments/assets/60374897-c723-40d8-a911-1fbc0b285c2f" />

<img width="997" height="494" alt="image" src="https://github.com/user-attachments/assets/a60caf29-74bd-406c-b2bf-a0f3ec366fe9" />

Se realiza la ejecución de jupyterlab:

<img width="1458" height="678" alt="image" src="https://github.com/user-attachments/assets/38c3a3f4-efde-4b3a-acaa-7f09a0889079" />

<img width="1916" height="965" alt="image" src="https://github.com/user-attachments/assets/532e7113-65a2-4cfb-b1fe-cd35587faffb" />

Dentro del entorno de juýterlab, se añade la carpeta "data" donde se almacenarán los datasets (.csv y SQL) para el entrenamiento y evaluación del modelo. Se añade el dataset "arabica_data_cleaned.csv":

<img width="512" height="196" alt="image" src="https://github.com/user-attachments/assets/b8ffc4d8-85ea-4b64-94d7-0d3b6af111fe" />

<img width="507" height="202" alt="image" src="https://github.com/user-attachments/assets/ebe93f2f-114a-4866-b11c-eec3231a29e9" />

Se continua con la elaboración de un script/notebook que genere el dataset en formato de tabla de base de datos SQL.

