# Bienvenido a la Wiki del Proyecto de PRACTICUM 1.1

Este proyecto tiene como objetivo mejorar la eficiencia de una base de datos mediante la depuración y limpieza de datos erróneos. A través de técnicas avanzadas de limpieza de datos utilizando **Scala** y **MySQL**, buscamos optimizar la calidad de los datos para su análisis posterior. El proyecto incluye el análisis y procesamiento de un conjunto de datos de películas, aplicando modelos lógicos, conceptuales y físicos en la gestión de bases de datos.

## 📂 Contenidos
- [Objetivo del Proyecto](#objetivo-del-proyecto)
- [Estructura de los Datos](#estructura-de-los-datos)
- [Lectura del CSV](#lectura-del-csv)
- [Análisis Exploratorio de Datos (EDA)](#análisis-exploratorio-de-datos-eda)
- [Herramientas Utilizadas](#herramientas-utilizadas)

## Objetivo del Proyecto

El propósito principal de este proyecto es **limpiar y depurar una base de datos** de películas, eliminando registros inconsistentes o erróneos. Para lograr esto, aplicamos diversas técnicas avanzadas de limpieza de datos usando **Scala** y sentencias de **MySQL**. Durante el proyecto, nos enfocamos en:

- Aplicar **librerías** que faciliten el procesamiento y limpieza de datos.
- Aplicar **modelos lógicos, conceptuales y físicos** en la estructura de la base de datos para asegurar su calidad y rendimiento.

## Estructura de los Datos

El conjunto de datos está compuesto por múltiples columnas que representan diversas características de cada película. A continuación se describe la estructura de los datos:

| Columna              | Tipo de Dato | Descripción                                                                                     |
|----------------------|--------------|-------------------------------------------------------------------------------------------------|
| **adult**            | boolean      | Película para adultos                                                                            |
| **belongs_to_collection** | JSON         | Si la película pertenece a una colección. Atributos del JSON: `id`, `name`, `poster_path`, `backdrop_path`  |
| **budget**           | double       | Presupuesto para la película                                                                    |
| **genres**           | JSON         | Lista de géneros de la película. Atributos: `id`, `name`                                          |
| **homepage**         | string       | URL de la página web oficial de la película                                                      |
| **id**               | int          | Identificador único de la película                                                                |
| **imdb_id**          | string       | Identificador único en la base de datos de IMDb                                                  |
| **original_language**| string       | Idioma en el que fue grabada la película                                                         |
| **original_title**   | string       | Nombre original de la película                                                                   |
| **overview**         | string       | Sinopsis de la película                                                                          |
| **popularity**       | double       | Popularidad de la película                                                                        |
| **poster_path**      | string       | Imagen de la película (URL)                                                                      |
| **production_companies** | JSON      | Compañías asociadas a la película. Atributos: `id`, `name`                                         |
| **release_date**     | date         | Fecha de lanzamiento                                                                              |
| **revenue**          | double       | Ingresos ganados                                                                                 |
| **runtime**          | double       | Duración de la película                                                                            |
| **status**           | string       | Estado de la película (e.g., "Released", "Rumored")                                              |
| **vote_average**     | double       | Promedio de votos                                                                                 |
| **vote_count**       | int          | Número de votos recibidos                                                                         |

## Lectura del CSV

Para leer el archivo CSV en Scala, utilizamos la librería **Tototoshi CSV**. El siguiente código muestra cómo abrir y leer un archivo CSV:

```scala
import com.github.tototoshi.csv._

val rutaCsv = "data/pi_movies_complete.csv"

// Leer el archivo CSV
implicit val csvFormat: DefaultCSVFormat = new DefaultCSVFormat {
  override val delimiter = ';' // Delimitador usado en el archivo
}

val reader = CSVReader.open(new File(rutaCsv))
val datos = reader.allWithHeaders()
```
## Análisis Exploratorio de Datos (EDA)
```scala
ANÁLISIS EXPLORATORIO DE DATOS DE: budget
min.: 0.0
avg.: 7301751.568110123
max.: 3.8E8
desviacion = 2.462756379339756E7
moda: Some(1.0E7)
=======================================
ANÁLISIS EXPLORATORIO DE DATOS DE: popularity
min.: 0.0
avg.: 3.714890243173323
max.: 123.167259
desviacion = 5.685295805726051
moda: Some(0.473322)
=======================================
ANÁLISIS EXPLORATORIO DE DATOS DE: revenue
min.: 0.0
avg.: 2.2700602734693877E7
max.: 1.118888979E9
desviacion = 9.03417264900478E7
moda: Some(6000000.0)
=======================================
ANÁLISIS EXPLORATORIO DE DATOS DE: runtime
min.: 0.0
avg.: 95.6265129682997
max.: 877.0
desviacion = 39.431514922820654
moda: Some(90.0)
=======================================
ANÁLISIS EXPLORATORIO DE DATOS DE: vote_average
min.: 0.0
avg.: 5.673641851106627
max.: 10.0
desviacion = 2.0106952429665057
moda: Some(6.0)
=======================================
ANÁLISIS EXPLORATORIO DE DATOS DE: vote_count
min.: 0.0
avg.: 230.30842196033342
max.: 14075.0
desviacion = 864.5387091781951
moda: Some(1.0)
=======================================
ANÁLISIS EXPLORATIVO DE FRECUENCIAS
===========================================

Frecuencia en columna 'adult':
False                          -> 3486
True                           -> 1
===========================================

Frecuencia en columna 'video':
False                          -> 3479
===========================================

Frecuencia en columna 'original_language':
en                             -> 2514
fr                             -> 205
de                             -> 106
it                             -> 105
ja                             -> 95
es                             -> 84
ru                             -> 58
ko                             -> 30
sv                             -> 29
zh                             -> 26
pl                             -> 23
hi                             -> 22
fi                             -> 22
nl                             -> 19
da                             -> 18
pt                             -> 11
cn                             -> 9
he                             -> 9
cs                             -> 8
tr                             -> 8
sr                             -> 7
th                             -> 7
el                             -> 5
ro                             -> 5
ka                             -> 4
bn                             -> 4
fa                             -> 4
hu                             -> 4
bs                             -> 3
sk                             -> 3
no                             -> 3
hr                             -> 3
ta                             -> 3
ar                             -> 3
xx                             -> 3
uk                             -> 3
80                             -> 2
is                             -> 2
90                             -> 2
tl                             -> 2
bg                             -> 2
et                             -> 2
ml                             -> 2
mn                             -> 2
35                             -> 1
cy                             -> 1
wo                             -> 1
84                             -> 1
lv                             -> 1
eu                             -> 1
lo                             -> 1
ab                             -> 1
103                            -> 1
87                             -> 1
id                             -> 1
kk                             -> 1
sl                             -> 1
===========================================

Frecuencia en columna 'status':
Released                       -> 3455
Rumored                        -> 13
Post Pro                       -> 5
In Produ                       -> 1
```
## Herramientas Utilizadas

A continuación, se muestran las herramientas utilizadas para la realización de proyecto:

<div style="display: flex; flex-wrap: wrap; justify-content: center;">
 <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/ef/JetBrains_IntelliJ_IDEA_Product_Icon.svg/1200px-JetBrains_IntelliJ_IDEA_Product_Icon.svg.png" width="100" height="100">
 <img src="https://cdn-icons-png.flaticon.com/512/6132/6132220.png" width="100">
 <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c9/DataGrip.svg/1024px-DataGrip.svg.png" width="100">
 <img src="https://w7.pngwing.com/pngs/385/582/png-transparent-mysql-workbench-macos-bigsur-icon-thumbnail.png" width="100">
 <img src="https://e7.pngegg.com/pngimages/646/324/png-clipart-github-computer-icons-github-logo-monochrome-thumbnail.png" width="100">