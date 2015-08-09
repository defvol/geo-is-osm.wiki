_Estas notas parten de un taller impartido en [DevF](http://devf.mx/) en Junio pasado._  

Lo primero es [descargar parte del mapa](http://wiki.openstreetmap.org/wiki/Downloading_data) libre. La recomendación general es usar servidores de terceros para no generar demanda a los servidores de OSM.

P. ej. de [Geofabrik](http://www.geofabrik.de/data/download.html)  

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

