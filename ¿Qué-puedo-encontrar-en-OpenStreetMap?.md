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

[Ver la lista de etiquetas en la Wiki de OpenStreetMap](http://wiki.openstreetmap.org/wiki/Map_Features)

En México hay 215733 nodos en México al 2015-06-24:

```sql
SELECT COUNT(*) FROM planet_osm_point;
```

¿Y en Guadalajara?

En [geojson.io](http://geojson.io/) puedes trazar polígonos y ver las coordenadas resultantes en GeoJSON

![bbox de gdl](https://raw.githubusercontent.com/rodowi/geo-is-osm/master/images/bbox-geojson-io.png)

```sql
SELECT COUNT(*)
FROM planet_osm_point
WHERE way && ST_Transform(
  ST_MakeEnvelope(-103.47816467285156, 20.58586702470395, -103.25981140136719, 20.779868983410857, 4326)
  , 3857);
```

Las 20 etiquetas más activas:
```sql
SELECT key, count(*) FROM
  (SELECT (each(tags)).key FROM planet_osm_point) AS stat
GROUP BY key
ORDER BY count DESC, key
LIMIT 20;
```

Accesibilidad en Guadalajara:
```sql
SELECT *
FROM planet_osm_point
WHERE way && ST_Transform(
  ST_MakeEnvelope(-103.47816467285156, 20.58586702470395, -103.25981140136719, 20.779868983410857, 4326)
  , 3857)
AND (tags @> '"wheelchair"=>"yes"');
```

El primer resultado está en: http://www.openstreetmap.org/node/1499856624

¿Dónde puedo comer en Guadalajara?
```sql
SELECT name, 
  tags->'cuisine' AS "Tipo de cocina",
  ST_X(ST_Transform(way, 4326)) lng,
  ST_Y(ST_Transform(way, 4326)) lat
FROM planet_osm_point
WHERE way && ST_Transform(
  ST_MakeEnvelope(-103.47816467285156, 20.58586702470395, -103.25981140136719, 20.779868983410857, 4326)
  , 3857)
AND (tags ? 'cuisine');
```

¿Qué tipo de comida predomina en Guadalajara?
```sql
SELECT tags->'cuisine' AS cuisine,
  COUNT(*) AS cuenta
FROM planet_osm_point
WHERE way && ST_Transform(
  ST_MakeEnvelope(-103.47816467285156, 20.58586702470395, -103.25981140136719, 20.779868983410857, 4326)
  , 3857)
AND (tags ? 'cuisine')
GROUP BY cuisine
ORDER BY cuenta DESC;
```