_Estas notas parten de un taller impartido en [DevF](http://devf.mx/) en Junio pasado._  

### Descarga una región de OSM

Lo primero es [descargar parte del mapa](http://wiki.openstreetmap.org/wiki/Downloading_data) libre. La recomendación general es usar servidores de terceros para no generar demanda a los servidores de OSM.

P. ej. de [Geofabrik](http://www.geofabrik.de/data/download.html) bajamos el [último snapshot de México](http://download.geofabrik.de/north-america/mexico.html); el mapa de México pesa 89MB en PBF!

_Nota: ¿Qué es PBF? La estructura original de los archivos de OSM está diseñada en formato XML, lo cuál es algo pesado, comparado con formatos binarios. [PBF](http://wiki.openstreetmap.org/wiki/PBF_Format) presenta una alternativa a XML, mucho más compacto y eficiente._

Ahora, teniendo Postgres y PostGIS instalado (ver [Referencias](https://github.com/rodowi/geo-is-osm/wiki/Referencias)) creamos una base de datos para almacenar los datos de OSM que acabamos de descargar.

_Nota: la forma más rápida y sencilla de instalar Postgres en OSX es con [Postgres.app](http://postgresapp.com/)._

Creamos la base desde la terminal interactiva [psql](http://www.postgresql.org/docs/9.2/static/app-psql.html):  

```bash
createdb --encoding=UTF8 --owner=georod osm
createlang plpgsql osm
```

Nos conectamos a la base y le agregamos la extensión PostGIS:
```bash
\list
\connect osm;
osm=# CREATE EXTENSION postgis;
CREATE EXTENSION
osm=# CREATE EXTENSION postgis_topology;
CREATE EXTENSION
osm=# SELECT PostGIS_Full_Version();
```

o desde fuera:
```bash
% sudo -u postgres psql -d gis -c 'CREATE EXTENSION postgis; CREATE EXTENSION hstore;'
```

### Importar OSM a PostGIS

Con [Osm2pgsql](http://wiki.openstreetmap.org/wiki/Osm2pgsql) podemos importar con un comando los datos descargados de OSM.  

```bash
osm2pgsql --database osm --username georod mexico.osm
```

_Nota: la manera más rápida y sencilla de instalar osm2pgsql en OSX es con `brew install osm2pgsql --with-protobuf-c`._

Validamos la estructura desde psql:
```bash
osm=# \d
              List of relations
 Schema |        Name        | Type  | Owner 
--------+--------------------+-------+--------
 public | geography_columns  | view  | rodowi
 public | geometry_columns   | view  | rodowi
 public | planet_osm_line    | table | georod
 public | planet_osm_point   | table | georod
 public | planet_osm_polygon | table | georod
 public | planet_osm_roads   | table | georod
 public | raster_columns     | view  | rodowi
 public | raster_overviews   | view  | rodowi
 public | spatial_ref_sys    | table | rodowi
(9 rows)
```

Caminos y carreteras (planet_osm_roads) en QGIS: 
![Caminos en OSM México](https://raw.githubusercontent.com/rodowi/geo-is-osm/master/images/osm-mexico-roads-qgis.png)

Ahora podemos extraer información de la base de datos usando SQL, p. ej. enlistar las paradas de camión:
```sql
SELECT name, ST_AsText(ST_Transform(way, 4326)) 
FROM planet_osm_point 
WHERE highway='bus_stop' 
ORDER BY name;
```

### Herramientas para explorar los datos

Además de sentencias SQL en Postgres, podemos utilizar las siguientes herramientas para visualizar o procesar los datos:  

* [TileMill - Working with PostGIS](https://www.mapbox.com/tilemill/docs/guides/postgis-work/) 
* [QGIS - PostGIS setup](http://docs.qgis.org/2.0/en/docs/training_manual/spatial_databases/spatial_functions.html?highlight=postgis)  

### Otros temas

* [Imposm](http://imposm.org) para importar datos a PostgreSQL/PostGIS.
