# Bienvenido a la Wiki del Proyecto de PRACTICUM 1.1

Este proyecto tiene como objetivo mejorar la eficiencia de una base de datos mediante la depuración y limpieza de datos erróneos. A través de técnicas avanzadas de limpieza de datos utilizando **Scala** y **MySQL**, buscamos optimizar la calidad de los datos para su análisis posterior. El proyecto incluye el análisis y procesamiento de un conjunto de datos de películas, aplicando modelos lógicos, conceptuales y físicos en la gestión de bases de datos.

## 📂 Contenidos
- [Objetivo del Proyecto](#objetivo-del-proyecto)
- [Estructura de los Datos](#estructura-de-los-datos)
- [Lectura del CSV](#lectura-del-csv)
- [Métodos de inserción](#métodos-de-inserción)
- [Análisis Exploratorio de Datos (EDA)](#análisis-exploratorio-de-datos-eda)
- [Consultas SQL (Ejemplos)](#consultas-sql-ejemplos)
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
| **status**           | string       | Estado de la película ("In Produ","Post Pro","Released","Rumored")                                              |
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
JSONS:
filas válidas.: 3471
filas inválidas.:26
ANÁLISIS EXPLORATORIO DE DATOS DE: 'budget'
min.: 0.0
avg.: 7301751.568110123
max.: 3.8E8
desviacion = 2.462756379339756E7
moda: Some(1.0E7)
=======================================
ANÁLISIS EXPLORATORIO DE DATOS DE: 'popularity'
min.: 0.0
avg.: 3.714890243173323
max.: 123.167259
desviacion = 5.685295805726051
moda: Some(0.473322)
=======================================
ANÁLISIS EXPLORATORIO DE DATOS DE: 'revenue'
min.: 0.0
avg.: 2.2700602734693877E7
max.: 1.118888979E9
desviacion = 9.03417264900478E7
moda: Some(6000000.0)
=======================================
ANÁLISIS EXPLORATORIO DE DATOS DE: 'runtime'
min.: 0.0
avg.: 95.6265129682997
max.: 877.0
desviacion = 39.431514922820654
moda: Some(90.0)
=======================================
ANÁLISIS EXPLORATORIO DE DATOS DE: 'vote_average'
min.: 0.0
avg.: 5.673641851106627
max.: 10.0
desviacion = 2.0106952429665057
moda: Some(6.0)
=======================================
ANÁLISIS EXPLORATORIO DE DATOS DE: 'vote_count'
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

## Métodos de inserción

A continuación mostraremos la metodología que nosotros utilizamos para hacer la inserción de los datos depurados, nosotros utilizamos dos métodos para hacer dicha inserción, el primer método será para la tabla completa de `Movies` y el segundo método será para las diversas tablas obtenidas en el transcurso del proyecto.

PRIMER MÉTODO:

Este método se divide en 3 objetos, el primer objeto que se mostrará será la conexión a la base de datos que utilizaremos para poder almacenar los datos, el segundo sería el método el cual tiene el cuerpo y la estructura del `Insert` que utilizaremos para poder almacenar los datos en las tablas, y el tercero será la utilización del objeto antes mencionado.

- 1er OBJETO `CONFIGURACION`:

```scala
package config_sql

import cats.effect.unsafe.implicits.global
import cats.effect.{IO, Resource}
import com.typesafe.config.ConfigFactory
import doobie.hikari.HikariTransactor

import scala.concurrent.ExecutionContext

object configuracion {

  private val connectEC: ExecutionContext = ExecutionContext.global

  def transactor: Resource[IO, HikariTransactor[IO]] = {
    val config = ConfigFactory.load().getConfig("db")
    HikariTransactor.newHikariTransactor[
      IO
    ](
      config.getString("driver"),
      config.getString("url"),
      config.getString("user"),
      config.getString("password"),
      connectEC // ExecutionContext requerido para Doobie
    )
  }
}
```

- 2do OBJETO `CODIGO`:

```scala
package sql_codigo

import doobie._
import doobie.implicits._

import cats.effect.unsafe.implicits.global
import cats.effect._

import cats.implicits._

import movie_case_class._
import config_sql.configuracion


object codigo {

  def insert(est: movie_table): ConnectionIO[Int] = {
    sql"""
       INSERT INTO movie (id, adult, budget, homepage, imdb_id,
       original_language, original_title, overview, popularity, poster_path,
       release_date, revenue, runtime, status, tagline, title, video, vote_average, vote_count)
       VALUES (
         ${est.id},
         ${est.adult},
         ${est.budget},
         ${est.homepage},
         ${est.imdb_id},
         ${est.original_language},
         ${est.original_title},
         ${est.overview},
         ${est.popularity},
         ${est.poster_path},
         CASE WHEN ${est.release_date} = 'NULL' THEN NULL ELSE ${est.release_date} END,
         ${est.revenue},
         ${est.runtime},
         CASE WHEN LENGTH(${est.status}) > 50 THEN NULL ELSE ${est.status} END,
         ${est.tagline},
         ${est.title},
         ${est.video},
         ${est.vote_average},
         ${est.vote_count}
       )
     """.update.run
  }

  //FUNCION PARA METER UNA LISTA DE OBJETOS A UNA DB
  def insertAll(est: List[movie_table]): IO[List[Int]] = {
    configuracion.transactor.use { xa =>
      est.traverse(t => insert(t).transact(xa))
    }
  }
}
```
- 3er FUNCIÓN `INSERT_MOVIE()`:
```scala
val pelilimpias = datosLimpios.distinctBy(_.id)


    val movie_table_list: List[movie_table] = pelilimpias.map { x =>
      movie_table(
        adult = x.adult,
        budget = x.budget,
        homepage = x.homepage,
        id = x.id,
        imdb_id = x.imdb_id,
        original_language = x.original_language,
        original_title = x.original_title,
        overview = x.overview,
        popularity = x.popularity,
        poster_path = x.poster_path,
        release_date = x.release_date,
        revenue = x.revenue.toDouble, // Asegurar que coincide con el tipo Double
        runtime = x.runtime.getOrElse(0), // Si runtime es Option[Int], extrae el valor o usa 0
        status = x.status,
        tagline = x.tagline,
        title = x.title,
        video = x.video,
        vote_average = x.vote_average,
        vote_count = x.vote_count.toDouble // Asegurar que coincide con el tipo Double
      )
    }.toList



    def insert_movie(): IO[Unit] = {
      codigo.insertAll(movie_table_list)
        .flatMap(result => IO.println(s"FILAS DE MOVIE: ${result.size}"))
    }

    insert_movie().unsafeRunSync()

  }
}
```
2DO METODO:
Este método, realiza el mismo procedimiento que el primer método solo que dicho método realiza las 3 operaciones en la misma función:

```scala
val datosFiltrados = datos.filter { fila =>
      val columnasExcluyendoId = fila - "id"
      columnasExcluyendoId.values.exists(_.trim.nonEmpty) &&
        !columnasExcluyendoId.values.forall(_.trim.toLowerCase == "<unset>")
    }.distinct

    println(s"Total de filas después de filtrar: ${datosFiltrados.size}")

    def parsearJson[T](jsonStr: String)(implicit reads: Reads[T]): Option[T] = {
      Try(Json.parse(jsonStr).as[T]).toOption
    }

    val belongsToCollectionData = datosFiltrados.flatMap { fila =>
      for {
        movieId <- Try(fila("id").trim.toInt).toOption
        jsonStr = fila.getOrElse("belongs_to_collection", "").trim if jsonStr.nonEmpty && jsonStr != "\"\""
        jsonLimpio = limpiarJsonCrew(jsonStr).replaceAll("'", "\"")
        jsonObj <- Try(Json.parse(jsonLimpio).validate[JsObject]).toOption.collect { case JsSuccess(obj, _) => obj }
        id <- (jsonObj \ "id").asOpt[Int]
        name = (jsonObj \ "name").asOpt[String].filter(_.nonEmpty).getOrElse("null")
        posterPath = (jsonObj \ "poster_path").asOpt[String].filter(_.nonEmpty).getOrElse("null")
        backdropPath = (jsonObj \ "backdrop_path").asOpt[String].filter(_.nonEmpty).getOrElse("null")
        collection = BelongsToCollection(id, name, posterPath, backdropPath)
      } yield (movieId, collection)
    }.distinct
    val distinctData = belongsToCollectionData.distinctBy(_._1).distinctBy(identity)
    distinctData.foreach { case (_, collection) =>
      writer.println(s"INSERT INTO belongs_to_collection (collection_id, collection_name, collection_poster_path, collection_backdrop_path) VALUES (${collection.id}, '${collection.name}', '${collection.posterPath}', '${collection.backdropPath}');")
    }

    println(s"Total de registros insertados: ${belongsToCollectionData.size}")
  } catch {
    case e: Exception => println(s"Error crítico: ${e.getMessage}")
  } finally {
    reader.close()
    writer.close()
  }
}
```
## Consultas SQL (Ejemplos)
En esté campo daremos un ejemplo de la adaptación del lenguaje de `SQL` en `scala` para poder realizar consultas con respecto a la base de datos:

- EJEMPLO 1
```scala
def obtenerPeliculasConMayorDuracion(): IO[List[(Int, String, Int)]] = {
      val query = sql"""
        SELECT movie_id, title, runtime
        FROM movie
        WHERE runtime > 0
        ORDER BY runtime DESC
        LIMIT 5;
      """.query[(Int, String, Int)].to[List]
      query.transact(xa)
    }
```
- EJEMPLO 2
```scala
def obtenerPeliculasConMasDe5Generos(): IO[List[(Int, String, Int)]] = {
      val query = sql"""
        SELECT m.movie_id, m.title, COUNT(mg.genre_id) AS total_genres
        FROM movieGenres mg
        JOIN movie m ON mg.movie_id = m.movie_id
        GROUP BY m.movie_id, m.title
        HAVING total_genres > 5;
      """.query[(Int, String, Int)].to[List]
      query.transact(xa)
    }
```
## Herramientas Utilizadas

A continuación, se muestran las herramientas utilizadas para la realización de proyecto:

<div style="display: flex; flex-wrap: wrap; justify-content: center;">
 <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/ef/JetBrains_IntelliJ_IDEA_Product_Icon.svg/1200px-JetBrains_IntelliJ_IDEA_Product_Icon.svg.png" width="100" height="100">
 <img src="https://cdn-icons-png.flaticon.com/512/6132/6132220.png" width="100">
 <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c9/DataGrip.svg/1024px-DataGrip.svg.png" width="100">
 <img src="https://w7.pngwing.com/pngs/385/582/png-transparent-mysql-workbench-macos-bigsur-icon-thumbnail.png" width="100">
 <img src="https://e7.pngegg.com/pngimages/646/324/png-clipart-github-computer-icons-github-logo-monochrome-thumbnail.png" width="100">