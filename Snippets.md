```sql
SELECT *
FROM denue_14
WHERE geom && 
    ST_MakeEnvelope(-103.40, 20.65, -103.38, 20.66, 4326);
```