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

## - ANALISIS EXPLORATIVO DE DATOS (EDA):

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

Frecuencia en columna 'adult':
False                          -> 3486
Robert Montgomery plays Jack Kelly, a shipping clerk who gives the boss tips on the links while romancing his daughter (Dorothy Jordan) in this fluffy, addition to what must be one of the most obscure of all movie subgenres: The Golf Musical! -> 1
It turns out that Julian pulled off a real estate scam and took off with the money. Carrie is obsessed with her brother. Her jealousy of Lily pushes her to discover the shady land deal for herself and she does everything she can to wreck their marriage. -> 1
But Peppino is not really interested in cultural affairs: He supports “La Revolución” and “General” Carasco, who utilizes the feastful premiere of “Richard III.” to raid Vera Cruz for Comandante Zapata. But shortly after the Mexican Army shows up with some canons in tow to sort things out. -> 1
The film included appearances by guitarist Adrian Belew, author William S. Burroughs (who famously briefly dances a slow tango with Anderson during one song), keyboardist Joy Askew, and percussionist David Van Tieghem. Also, Barry Sonnenfeld, who was early in his movie-making career, receives an early film credit for operating second projection camera on this film. -> 1
Academy Award®-nominated director Daniel Raim (The Man on Lincoln’s Nose), captures the late life coming together of renowned art directors Robert Boyle (North by Northwest, The Birds), Henry Bumstead (To Kill a Mockingbird, The Sting) and Albert Nozaki (The War of the Worlds, The Ten Commandments), storyboard illustrator Harold Michelson (The Graduate, Star Trek: The Motion Picture), and master cinematographers Haskell Wexler (Who’s Afraid of Virginia Woolf?, Medium Cool) and Conrad Hall (In Cold Blood, Butch Cassidy and the Sundance Kid).  These prolif -> 1
Guidi and Padre Albino, Italian like him, succeed to flee and save Carasco accidentially from the firing squad. Whereas the latter coninues his re -> 1
A melancholy, inescapable cycle on the brink of womanhood - infinitely. -> 1
The film was produced and directed by documentarians Kate Davis and David Heilbroner, and is based on the book by historian David Carter, Stonewall: The Riots That Sparked the Gay Revolution. The title theme is by Gary Lionelli. -> 1
True                           -> 1
A series of lessons on discipline, desire, discovery, and disappearance. -> 1
The film follows 57-year-old “Tiger Temple,” who earns the title of China’s first citizen reporter after he impulsively documents an unfolding murder and 27-year-old “Zola” who recognizes the opportunity to increase his fame and future prospects by reporting on sensitive news throughout China. -> 1
A mansion perched on a Cycladic rock. -> 1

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

Frecuencia en columna 'status':
Released                       -> 3455
Rumored                        -> 13
Post Pro                       -> 5
In Produ                       -> 1
[{"userId":251197,"rating":1.0,"timestamp":1391675766},{"userId":128539,"rating":4.5,"timestamp":1452359571},{"userId":65876,"rating":1.0,"timestamp":1393122005}] -> 1
[{"userId":83312,"rating":2.0,"timestamp":1482247129},{"userId":219729,"rating":3.0,"timestamp":1469392101},{"userId":81593,"rating":4.0,"timestamp":1445790803}] -> 1
{"userId":54406,"rating":4.5,"timestamp":1479037564} -> 1
[{"userId":200861,"rating":3.0,"timestamp":1496400672},{"userId":167809,"rating":2.0,"timestamp":1477266394},{"userId":165232,"rating":5.0,"timestamp":1436140573},{"userId":268239,"rating":3.0,"timestamp":1485642660},{"userId":251197,"rating":1.0,"timestamp":1451330006},{"userId":108212,"rating":3.0,"timestamp":1447887111}] -> 1
{"userId":55790,"rating":3.0,"timestamp":1462647810} -> 1
[{"userId":45811,"rating":4.0,"timestamp":1484395416},{"userId":56244,"rating":2.5,"timestamp":1469890449},{"userId":131718,"rating":3.5,"timestamp":1438292428},{"userId":222647,"rating":3.0,"timestamp":1489811029},{"userId":115995,"rating":4.0,"timestamp":1422909778}] -> 1
[{"userId":45811,"rating":3.0,"timestamp":1498895335},{"userId":35284,"rating":3.0,"timestamp":1448512813},{"userId":136340,"rating":2.0,"timestamp":1462713414},{"userId":245637,"rating":3.5,"timestamp":1436565259},{"userId":61161,"rating":4.0,"timestamp":1457351762},{"userId":98787,"rating":4.5,"timestamp":1466871063},{"userId":51256,"rating":3.5,"timestamp":1495053447},{"userId":75142,"rating":0.5,"timestamp":1486910993},{"userId":101276,"rating":3.0,"timestamp":1462783946},{"userId":258253,"rating":1.5,"timestamp":1486760650},{"userId":78447,"rating":1.5,"timestamp":1476835888},{"userId":79843,"rating":2.5,"timestamp":1442818246},{"userId":210792,"rating":4.0,"timestamp":1467114631},{"userId":213570,"rating":0.5,"timestamp":1467643871}] -> 1
[{"userId":184345,"rating":2.0,"timestamp":1440288675},{"userId":78910,"rating":1.0,"timestamp":1494280569},{"userId":213057,"rating":1.0,"timestamp":1437317754},{"userId":270123,"rating":1.5,"timestamp":1436135268},{"userId":48747,"rating":2.0,"timestamp":1448481657},{"userId":37222,"rating":1.5,"timestamp":1486061372},{"userId":128429,"rating":0.5,"timestamp":1494615466},{"userId":129148,"rating":2.0,"timestamp":1439517555},{"userId":134719,"rating":3.0,"timestamp":1442786318},{"userId":167809,"rating":0.5,"timestamp":1417730410},{"userId":251197,"rating":1.0,"timestamp":1401666883},{"userId":259374,"rating":2.5,"timestamp":1427733689}] -> 1

Frecuencia en columna 'video':
False                          -> 3479