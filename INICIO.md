# 1.- Introducción


# 2.- Marco teórico de las tecnologías/librerías usadas

### Pandas

Pandas es una biblioteca de Python ampliamente utilizada para el análisis y manipulación de datos. Proporciona estructuras de datos flexibles, como DataFrames y Series, que permiten trabajar con datos tabulares y de series temporales. Además, Pandas ofrece herramientas para limpiar, transformar y visualizar datos

Más información en https://pandas.pydata.org/docs/

### Matplotlib

Matplotlib es una biblioteca de Python ampliamente utilizada para crear visualizaciones estáticas, animadas e interactivas. Con Matplotlib, puedes generar gráficos de calidad de publicación, personalizar el estilo visual y el diseño, y exportar a varios formatos de archivo

Más información en https://matplotlib.org/stable/index.html

### Pygwalker

PyGWalker es una biblioteca de Python diseñada para el análisis exploratorio de datos con visualización, simplifica el flujo de trabajo de análisis de datos y visualización en Jupyter Notebook. Convierte tus dataframes de pandas (y también dataframes de polars) en una interfaz de usuario de tablero de control para la exploración visual.

Más información en https://pypi.org/project/pygwalker/

### Bokeh

Bokeh es una biblioteca de visualización Python de nueva generación que permite crear gráficos y objetos visuales elegantes y de aspecto profesional, permite crear gráficos como diagramas de líneas, barras, histogramas, distribuciones, etc., con leyendas, texto y otras anotaciones

Más información en https://pypi.org/project/bokeh/

### db-sqlite

[db-sqlite3] es una biblioteca de Python que proporciona una interfaz para trabajar con bases de datos SQLite.

SQLite es una base de datos ligera que no requiere un proceso de servidor separado. A diferencia de la mayoría de las bases de datos SQL, SQLite lee y escribe directamente en archivos de disco ordinarios. Puedes usar SQLite para almacenamiento interno de datos en aplicaciones o como prototipo antes de migrar a bases de datos más grandes como PostgreSQL u Oracle.

# 3.- Descripción del dataset usado

### DATASET "datasetCovid.csv"
El primer dataset utilizado se encuentra en el archivo "datasetCovid.csv", el cual contiene información de pacientes que fueron ingresados por riesgo de Covid.

Este Dataset contiene 100000 filas y 12 columnas. A continuación se muestran las columnas que se encontraron:

Index(['Unnamed: 0.1', 'Unnamed: 0', 'N', 'county', 'age_group', 'gender',
       'date', 'cases', 'deaths', 'recovered', 'provincia', 'passport'],
      dtype='object')

De estas columnas se prevé que se eliminaran las que no aporten información necesaria para el fin del ejercicio, las cuales son: 'Unnamed: 0.1', 'Unnamed: 0', 'N', 'county', 'age_group', 'cases'

### DATASET 'DataPersonasCOVID.sql' 
El segundo Dataset se encuentra en el archivo 'DataPersonasCOVID.sql'. Este dataset es una base de datos SQLite, contiene información de los pacientes recibidos en consulta.

Contiene 100000 filas y 3 columnas. Las columnas contienen la siguiente información: 'passport', 'age', 'provincia'.

### Unión de los dos Datasets

Se utiliza las columnas 'passport', 'provincia' de ambos datasets para unirlos por medio del metodo .merge 

# 4.- Descripción de los pasos realizados en el proyecto (Incluir una breve descripción de las visualizaciones generadas)

Para el presente proyecto se siguieron los siguientes pasos:

### Conexión a base SQLite

a.- Conectar a la base de datos SQLite en memoria

b.- Crear un cursor para ejecutar comandos SQL

c.- Leer el contenido del archivo SQL de MySQL

d.- Ejecutar las instrucciones SQL de MySQL para crear la tabla y cargar los datos

e.- Consulta SQL para seleccionar todos los datos de la tabla "tabla_datos"

f.- Leer los datos de la tabla en un DataFrame de pandas

g.- Cerrar la conexión a la base de datos SQLite

### Lectura de archivo tipo CSV
Por medio de la librería panda se crea un dataframe a partir del archivo .CSV

### Fusión de los dos Dataframe
Se fusiona los dos Datafame por medio de la Método pd.merge

Más información en https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.merge.html#pandas.DataFrame.merge

### Preprocesamiento y limpieza de datos
Se eliminan las columnas que no aportan información relevante para el caso por medio del método .drop()

Más información del método drop()   https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop.html

### Creación de Funciones
Función para procesar columnas y categorizar una serie de Estado de Paciente.

Función para procesar por medio de la fecha de nacimiento, la edad y los grupos etarios determinados

### Categorizar el Estado del paciente
Se utiliza la función creada anteriormente, CategorizarEstado(), esta función devuelve una nueva columna al Dataframe llamada StatePErson, con la información clasificada en 3 categorías, Muerto, Recuperado o no Infectado.

### Categorizar la Edad a partir de la fecha de nacimiento.
Por medio del método pd.to_datatime(), se extrae el año, el mes, y el día en columnas separadas, a partir de la fecha de nacimiento

Se utiliza la función creada anteriormente, CategorizarEdad(), esta función devuelve una nueva columna al Dataframe llamada AgeGroup, con la información clasificada en 4 grupos etarios: joven, adulto joven, adulto y tercera edad.

### limpieza y verificación
Se elimina las columnas que no aportan información adicional al análisis, o de las cuales ya se han extraído información como la fecha de nacimiento, y se verifica si existen valores nulos en el Dataframe or medio del método .isnull()

# 4.1.- Descripción de las visualizaciones.

### Gráficos con Matplotlib

Primer Gráfico: Barras apiladas de pacientes por provincias, se apilan los pacientes muertos, recuperados y no infectados.

a.- Se crea Dataframe independientes por cada categoría

b.- cuenta los valores por cada una de las categorías y los agrega a cada provincia.

c.- se coloca la leyenda de las categorías

d.- se muestra el gráfico

Segundo Gráfico: Barras apiladas de pacientes por grupo etario, se apilan los pacientes muertos, recuperados y no infectados.
Se sigue la misma metodología que el gráfico anterior, con la diferencia que se toma los datos de la columna AgeGroup y no de Provincia.

### Gráficos con Bukeh

a.- Agrupar por año y estado de Persona, y cuente los resultados

b.- Gire los datos para crear columnas separadas para cada estadoPersona

c.- Cree un ColumnDataSource a partir de los datos pivotados

d.- Cree un objeto Range1d para el argumento x_range

e.- Crea una figura con un gráfico de barras.

f.- mostrar la trama

### Gráficos con PygWalker












# 5.- Conclusiones

# 6.- Bibliografía
