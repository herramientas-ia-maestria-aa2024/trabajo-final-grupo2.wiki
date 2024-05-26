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