Buscar registros del DENUE en un bounding box

```sql
SELECT *
FROM denue_14
WHERE geom && 
    ST_MakeEnvelope(-103.40, 20.65, -103.38, 20.66, 4326);
```

Importar GeoJSON a Postgresql

```
ogr2ogr -f PostgreSQL PG:"host=localhost user=georod dbname=gov" mi-bici.json
```