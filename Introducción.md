# Bienvenido a la Wiki del Proyecto de PRACTICUM 1.1

Aquí encontrarán toda la documentación necesaria para la realización de nuestro proyecto.

## 📂 Contenidos  
- [Informe](Informe)
- [Metodología](Metodología)
- [Resultados](Resultados)
- [FAQ](FAQ)

# Informe
Este proyecto tiene como objetivo mejorar la eficiencia de una base de datos mediante la limpieza y depuración de datos inconsistentes o erróneos. Para ello, se implementan técnicas avanzadas de limpieza utilizando el lenguaje de programación Scala y diferentes sentencias de MySQL, un sistema de gestión de bases de datos relacionales de código abierto.

Nuestro objetivo principal en este proyecto es aplicar conocimientos propuestos por nuestros docentes tutores como lo es la aplicación de ciertas librerías para la facilitación del procesamiento de datos u como la aplicación de los diferentes tipos de modelos que se puede aplicar a una base de datos como lo son los Lógicos, conceptuales y físicos
## Descripción de Datos
```
Columna | Tipo de Dato | Descripción

adult | boolean | Pelicula para adultos
belongs_to_collection | JSON | Si la pelicula pertenece a una colecccion  Atributos del json:  - id (identificador único de la colección) - name (nombre de la colección) - poster_path (ruta de la imagen del cartel) - backdrop_path (ruta de la imagen de fondo).
budget | double | Presupuesto para la pelicula
genres | JSON | Lista de generos de la pelicula  Atributos del json: - id (identificador único) - name (nombre del género)
homopage | string | URL de la pagina web oficial de la pelicula
Id | int | Identificador único de la película
imdb_id | string | identificador único de una entidad en la base de datos de películas en línea Internet Movie Database
original_language | string | Idioma en el que fue grabada la película
original title | string | Nombre original de la película
overview | string | Sinopsis de la pelicula
popularity | double | Popularidad de la pelicula
poster_path | string | Imagen de la pelicula (URL)
production_companies | JSON | Compañias asociadas a la pelicula  Atributos del json:  - id (identificador único) - name (nombre de la compañía)
production-countries | JSON | Paises donde se estreno la pelicula  Atributos del json: - iso_3166_1 (código para representar los nombres de los países) - name (nombre del país)
release_date | fecha | Fecha de lanzamiento
revenue | double | Ingresos ganados
runtime | double | Duracion de la pelicula
spoken_languages | JSON | Lista de idiomas de la pelicula. Atributos del json: - iso _639_1 (código que identifica los principales idiomas del mundo) - name (nombre del idioma)
status | string | Estado pelicula
tagline | string | Lema de la pelicula
title | string | Titulo de la pelicula
video | boolean | Video asociado a la pelicula
vote_average | double | Votos promedio
vote_count | int | Numero de votos recibidos
keywords | JSON | Palabras claves  Atributos del json: - id (identificador único) - name (nombre de la palabra clave)
cast | JSON | Actores participantes
crew | JSON | Empleados del equipo tecnico
ratings | JSON | Calificacion de la pelicula

```
## Lectura CSV
Usando Tototoshi en Scala
```
import com.github.tototoshi.csv._

val rutaCsv = "data/pi_movies_complete.csv"

  // Leer el archivo CSV
  implicit val csvFormat: DefaultCSVFormat = new DefaultCSVFormat {
    override val delimiter = ';' // Delimitador usado en el archivo
  }

  val reader = CSVReader.open(new File(rutaCsv))
  val datos = reader.allWithHeaders()
```

## ANALISIS EXPLORATIVO DE DATOS (EDA):

```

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