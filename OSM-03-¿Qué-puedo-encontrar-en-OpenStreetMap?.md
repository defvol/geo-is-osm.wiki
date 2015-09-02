### Descarga el mapa de México

Ve la entrada [Descarga una región de OSM](https://github.com/rodowi/geo-is-osm/wiki/OSM-02-Analizando-OpenStreetMap-con-PostGIS#descarga-una-regi%C3%B3n-de-osm).

### Crea una base de datos con PostGIS

```bash
createdb --encoding=UTF8 --owner=georod osm
psql -d osm -c 'CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology; CREATE EXTENSION hstore;'  
```

### Importar OSM a Postgres usando [osm2pgsql](http://wiki.openstreetmap.org/wiki/Osm2pgsql)  

```bash
osm2pgsql --database osm --username georod --hstore mexico-latest.osm.pbf
```

_Nota: por default importará con proyección SRS 900913 (Spherical Mercator)._

_Nota: el parámetro hstore es muy recomendable, ya que integra tags en una columna de tipo hstore, que es similar a los diccionarios de python. Esto te permite hacer mejores queries y buscar etiquetas no tan comunes. Para mayor información ve a [la documentación de osm2pgsql](http://wiki.openstreetmap.org/wiki/Osm2pgsql#hstore)._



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