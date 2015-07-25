### Descarga el mapa de México

Para evitar saturar los servidores oficiales, descargamos el último snapshot de Geofabrik: 

http://download.geofabrik.de/north-america/mexico.html

El mapa de México pesa 89MB en PBF!

### Importar OSM a Postgres usando [osm2pgsql](http://wiki.openstreetmap.org/wiki/Osm2pgsql)  

```
osm2pgsql --database osm --username georod --hstore mexico-latest.osm.pbf
```

Nota: por _default_ importará con proyección SRS 900913 (Spherical Mercator)


