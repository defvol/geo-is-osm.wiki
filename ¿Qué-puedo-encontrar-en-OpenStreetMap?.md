### Descarga el mapa de México

Para evitar saturar los servidores oficiales, descargamos el último snapshot de Geofabrik: 

http://download.geofabrik.de/north-america/mexico.html

El mapa de México pesa 89MB en PBF!

### Importar OSM a Postgres usando [osm2pgsql](http://wiki.openstreetmap.org/wiki/Osm2pgsql)  

```
osm2pgsql --database osm --username georod --hstore mexico-latest.osm.pbf
```

Nota: por _default_ importará con proyección SRS 900913 (Spherical Mercator)

### Crea una base de datos con PostGIS

```
createdb --encoding=UTF8 --owner=georod osm
psql -d osm -c 'CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology; CREATE EXTENSION hstore;'  
```

### ¿Qué puedo encontrar en OpenStreetMap?  

En México hay 215733 nodos en México al 2015-06-24:

```sql
SELECT COUNT(*) FROM planet_osm_point;
```

Las 20 etiquetas más activas:
```sql
SELECT key, count(*) FROM
  (SELECT (each(tags)).key FROM planet_osm_point) AS stat
GROUP BY key
ORDER BY count DESC, key
LIMIT 20;
```
