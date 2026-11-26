# Datos crudos (`raw/`)

Archivos CSV generados por los scripts de `scripts/`, tal como los devuelven las APIs (sin limpieza). Son el origen de la ingesta con NiFi hacia la zona landing de HDFS; la limpieza y las reglas de negocio se aplican después con Spark.

- **Codificación:** UTF-8, separador `,`, primera fila con encabezado.
- **Fuentes:** [Last.fm API](https://www.last.fm/api), [Spotify Web API](https://developer.spotify.com/documentation/web-api) y [API del Banco Mundial](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392) (World Development Indicators).
- **Extracción:** ranking del 2026-11-17 (top 800); Spotify entre el 2026-11-14 y el 2026-11-25 (repartido entre los 3 integrantes y consolidado con `consolidar.py`); Last.fm de artistas entre el 2026-11-16 y el 2026-11-26; Banco Mundial el 2026-11-26.

## Archivos

| Archivo | Filas | Fuente | Script | Contenido |
|---|---|---|---|---|
| `lastfm_ranking_pais.csv` | 8.000 | Last.fm | `01_lastfm_ranking_pais.py` | Top 800 temas por país (10 países) |
| `spotify_temas.csv` | 3.192 | Spotify | `02_spotify_temas.py` | Cada tema del ranking cruzado con Spotify |
| `spotify_tema_artista.csv` | 4.074 | Spotify | `02_spotify_temas.py` | Artistas que participan en cada tema |
| `spotify_albumes.csv` | 2.229 | Spotify | `03_spotify_albumes.py` | Álbum de cada tema |
| `lastfm_artistas.csv` | 1.324 | Last.fm | `04_lastfm_artistas.py` | Oyentes y reproducciones de cada artista |
| `lastfm_artista_tags.csv` | 10.601 | Last.fm | `05_lastfm_artista_tags.py` | Etiquetas (géneros) de cada artista |
| `bm_poblacion_edad.csv` | 22.440 | Banco Mundial | `06_bm_poblacion_edad.py` | Población por país, año, grupo de edad y sexo |

La extracción está completa: todos los temas del ranking, sus álbumes y sus artistas fueron procesados.

## Relaciones

```
lastfm_ranking_pais ──(tema, artista)──> spotify_temas ──(album_id)──> spotify_albumes
                       = (lastfm_tema,          │
                          lastfm_artista)       └──(spotify_id)──> spotify_tema_artista ──(artista_id)──> lastfm_artistas
                                                                                         └──(artista_id)──> lastfm_artista_tags
lastfm_ranking_pais ──(pais)──> bm_poblacion_edad
```

Last.fm y Spotify no comparten identificadores: el ranking se une a los temas por el par nombre de tema + nombre de artista de Last.fm. A partir de ahí todo se relaciona con los identificadores de Spotify (`spotify_id`, `album_id`, `artista_id`).

---

## `lastfm_ranking_pais.csv`

Temas más escuchados en cada país según Last.fm (método `geo.getTopTracks`). Una fila por país y posición.

| Columna | Tipo | Descripción |
|---|---|---|
| `fecha_extraccion` | fecha | Día en que se descargó el ranking (`AAAA-MM-DD`). |
| `pais` | texto | País del ranking, con el nombre en inglés que usa Last.fm (ej. `Uruguay`, `United States`). |
| `posicion` | entero | Posición del tema en el ranking del país, de 1 a 800. Calculada por el script, ya que Last.fm numera cada página desde 0. |
| `tema` | texto | Nombre del tema en Last.fm. |
| `artista` | texto | Nombre del artista en Last.fm. |
| `listeners` | entero | Oyentes del tema en ese país según Last.fm. Depende de la cantidad de usuarios de Last.fm en cada país, por lo que no es comparable entre países. |
| `duracion_seg` | entero | Duración del tema en segundos. `0` significa que Last.fm no tiene el dato. |
| `tema_mbid` | texto | Identificador MusicBrainz del tema. Vacío en 1.371 filas y frecuentemente desactualizado. |
| `artista_mbid` | texto | Identificador MusicBrainz del artista. Vacío en 546 filas. |

**Clave:** (`pais`, `posicion`). Un mismo tema aparece en varios países: hay 3.187 pares tema + artista distintos.

---

## `spotify_temas.csv`

Resultado de buscar en Spotify cada par tema + artista del ranking. Una fila por par de Last.fm, se haya encontrado o no.

| Columna | Tipo | Descripción |
|---|---|---|
| `lastfm_tema` | texto | Nombre del tema en Last.fm (clave de unión con el ranking). |
| `lastfm_artista` | texto | Nombre del artista en Last.fm (clave de unión con el ranking). |
| `spotify_id` | texto | Identificador del tema en Spotify. Vacío si no se encontró (3 casos: *Novacane* — Frank Ocean, *I LOVE...* — Official髭男dism y *Nadie Esta Hablando De Amar* — Jesp7Tearz). |
| `nombre` | texto | Nombre del tema en Spotify. |
| `isrc` | texto | Código internacional de la grabación (ISRC). |
| `duracion_ms` | entero | Duración en milisegundos. |
| `explicito` | booleano | `True` si el tema tiene contenido explícito. |
| `numero_pista` | entero | Número de pista dentro del álbum. |
| `album_id` | texto | Identificador del álbum en Spotify. |
| `album_tipo` | texto | `album`, `single` o `compilation`. |
| `album_fecha` | texto | Fecha de lanzamiento del álbum. Su formato depende de `album_fecha_precision`. |
| `album_fecha_precision` | texto | `day` (`AAAA-MM-DD`) o `year` (`AAAA`, 144 temas). Spotify también admite `month` (`AAAA-MM`), pero no aparece en estos datos. |

**Clave:** (`lastfm_tema`, `lastfm_artista`). Hay 19 casos de pares de Last.fm distintos que apuntan al mismo `spotify_id` (variantes del nombre). Además hay 5 pares que vienen de la primera extracción (top 200 del 12/11) y ya no están en el ranking del 17/11; el cruce con el ranking los descarta.

**Edición elegida:** un tema aparece en varias ediciones (single, álbum, recopilación). Entre los resultados de la búsqueda con el mismo ISRC, el script elige la de fecha más antigua que no sea compilación. Por eso `album_fecha` aproxima la fecha de lanzamiento original del tema.

---

## `spotify_tema_artista.csv`

Artistas que participan en cada tema de Spotify. Permite identificar colaboraciones.

| Columna | Tipo | Descripción |
|---|---|---|
| `spotify_id` | texto | Identificador del tema en Spotify. |
| `artista_id` | texto | Identificador del artista en Spotify. |
| `artista_nombre` | texto | Nombre del artista en Spotify. |
| `orden` | entero | Orden del artista en los créditos del tema. `1` es el artista principal. |

**Clave:** (`spotify_id`, `artista_id`). 620 temas tienen dos o más artistas.

---

## `spotify_albumes.csv`

Datos de cada álbum (endpoint `albums/{id}` de Spotify).

| Columna | Tipo | Descripción |
|---|---|---|
| `album_id` | texto | Identificador del álbum en Spotify. |
| `nombre` | texto | Nombre del álbum. |
| `tipo` | texto | `album`, `single` o `compilation`. |
| `fecha` | texto | Fecha de lanzamiento, con el formato que indica `fecha_precision`. |
| `fecha_precision` | texto | `day` o `year` (Spotify también admite `month`, que no aparece en estos datos). |
| `total_temas` | entero | Cantidad de temas del álbum. |
| `artista_principal_id` | texto | Identificador en Spotify del primer artista del álbum. |
| `copyright_c` | texto | Texto de derechos sobre la obra (©). Vacío en 412 álbumes. |
| `copyright_p` | texto | Texto de derechos sobre la grabación (℗). Es la fuente para obtener el sello discográfico. Vacío en 25 álbumes. |

**Clave:** `album_id`. Los textos de copyright no están normalizados (1.570 valores distintos, que mezclan sello, distribuidora y licencias); el sello o grupo discográfico se obtiene en el refinamiento.

---

## `lastfm_artistas.csv`

Información de Last.fm de cada artista de Spotify (método `artist.getInfo`, buscando por nombre con autocorrección).

| Columna | Tipo | Descripción |
|---|---|---|
| `artista_id` | texto | Identificador del artista en Spotify. |
| `artista_nombre` | texto | Nombre del artista en Spotify (el que se buscó en Last.fm). |
| `lastfm_nombre` | texto | Nombre del artista en Last.fm. Puede diferir por la autocorrección (ej. *Kenshi Yonezu* → *米津玄師*). |
| `mbid` | texto | Identificador MusicBrainz del artista. Vacío en 298 filas. |
| `listeners` | entero | Oyentes totales del artista en Last.fm (histórico, global). |
| `playcount` | entero | Reproducciones totales del artista en Last.fm (histórico, global). |

**Clave:** `artista_id`. Seis artistas no fueron encontrados en Last.fm (*Chesyprod*, *John + Jane Q. Public*, *y0nky1*, *luhplu2o*, *Tomasjoaquin*, *Etienne de Crécy*): sus columnas de Last.fm quedan vacías.

---

## `lastfm_artista_tags.csv`

Etiquetas que los usuarios de Last.fm asignaron a cada artista (método `artist.getTopTags`, hasta 10 por artista).

| Columna | Tipo | Descripción |
|---|---|---|
| `artista_id` | texto | Identificador del artista en Spotify. |
| `tag` | texto | Etiqueta (ej. `reggaeton`, `rock argentino`, `k-pop`). |
| `peso` | entero | Peso de la etiqueta, de 0 a 100, relativo a la etiqueta más usada del artista (que vale 100). |
| `orden` | entero | Posición de la etiqueta para el artista, de 1 a 10. |

**Clave:** (`artista_id`, `tag`). 134 artistas no tienen etiquetas y no aparecen en este archivo. Las etiquetas no son solo géneros: también incluyen nacionalidades (`japanese`, `mexico`) y variantes de un mismo género (`hip-hop` / `hip hop`), que se depuran en el refinamiento.

---

## `bm_poblacion_edad.csv`

Población a mitad de año de los 10 países del ranking, por grupo de 5 años de edad y sexo (indicadores `SP.POP.<grupo>.FE` y `SP.POP.<grupo>.MA` de los World Development Indicators del Banco Mundial). Todos los años disponibles, de 1960 a 2025. Una fila por país, año, grupo y sexo.

| Columna | Tipo | Descripción |
|---|---|---|
| `pais_iso3` | texto | Código ISO 3166 alfa-3 del país (ej. `URY`, `USA`). |
| `pais` | texto | Nombre del país en inglés, igual que en `lastfm_ranking_pais.csv` (clave de unión con el ranking). |
| `anio` | entero | Año de la estimación. |
| `indicador` | texto | Código del indicador en el Banco Mundial (ej. `SP.POP.2024.FE`). |
| `grupo_edad` | texto | Grupo de edad: `00-04`, `05-09`, …, `75-79`, `80+`. |
| `edad_desde` | entero | Edad inicial del grupo. |
| `edad_hasta` | entero | Edad final del grupo. Vacío en `80+`, que es un grupo abierto. |
| `sexo` | texto | `F` (mujeres) o `M` (hombres). |
| `poblacion` | entero | Cantidad de personas. |

**Clave:** (`pais_iso3`, `anio`, `grupo_edad`, `sexo`). No hay valores vacíos: 10 países × 66 años × 17 grupos × 2 sexos. La suma de los grupos coincide con la población total del Banco Mundial (`SP.POP.TOTL`), salvo diferencias de 1 a 5 personas por redondeo. Como los grupos son de 5 años, la edad media, la mediana y la moda que se calculen en el refinamiento son aproximadas, y el grupo abierto `80+` necesita un supuesto (por ejemplo, 85 años como punto medio).
