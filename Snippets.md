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