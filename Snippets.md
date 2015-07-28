Buscar registros del DENUE en un bounding box

```sql
SELECT *
FROM denue_14
WHERE geom && 
    ST_MakeEnvelope(-103.40709686279295, 20.705381017060358, -103.37448120117188, 20.730749571166943, 4326);
```

Importar GeoJSON a Postgresql

```
ogr2ogr -f PostgreSQL PG:"host=localhost user=georod dbname=gov" mi-bici.json
```

Utilizar [ST_Contains](http://postgis.net/docs/manual-1.4/ST_Contains.html) y [ST_GeomFromText](http://www.postgis.org/docs/ST_GeomFromText.html) de PostGIS para enlazar datos de georeferencia (p. ej. tweets, checkins) con polígonos (p. ej. manzanas o AGEB de INEGI):

```sql
SELECT cvegeo, COUNT(*) AS frec
FROM (SELECT * FROM foursquare) AS f
JOIN df_manzanas ON
ST_Contains(geom, 
  ST_GeomFromText('POINT(' || f.lng || ' ' || f.lat || ')', 4326)
)
GROUP BY cvegeo
```

