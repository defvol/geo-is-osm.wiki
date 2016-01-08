En [02](https://github.com/rodowi/geo-is-osm/wiki/OSM-02-Analizando-OpenStreetMap-con-PostGIS) y [03](https://github.com/rodowi/geo-is-osm/wiki/OSM-03-%C2%BFQu%C3%A9-puedo-encontrar-en-OpenStreetMap%3F) revisamos como hacer análisis de los datos de OSM usando PostGIS. Ahora mostraré cómo hacerlo sobre [Vector Tiles](https://www.mapbox.com/developers/vector-tiles/) usando [TileReduce](https://www.mapbox.com/blog/tile-reduce-3/) y [OSM QA Tiles](http://osmlab.github.io/osm-qa-tiles/).

La ventaja es que con unas [pocas líneas de Javascript podemos hacer queries en todo el mundo](https://github.com/mapbox/tile-reduce/blob/master/examples/count/count.js).

## 1 Descarga QA tiles

En este caso bajaré los Vector Tiles de México de [esta liga](http://osmlab.github.io/osm-qa-tiles/country.html).

Descargar y descomprimir:
```bash
➜ wget https://s3.amazonaws.com/mapbox/osm-qa-tiles/latest.country/mexico.mbtiles.gz
➜ gunzip mexico.mbtiles.gz
```

Prueba utilizando SQLite:
```bash
➜ sqlite3 mexico.mbtiles
sqlite> .tables
geocoder_data  grid_key       grids          keymap         metadata
grid_data      grid_utfgrid   images         map            tiles
sqlite> select * from metadata;
scheme|tms
basename|mexico.mbtiles
id|12232015020423.planet
filesize|23874664448
name|mexico.mbtiles
description|mexico.mbtiles
version|1
minzoom|12
maxzoom|12
center|-102.744140625,23.607323012100565,12
bounds|-118.388671875,14.519780046326085,-87.099609375,32.69486597787505
type|overlay
format|pbf
json|{"vector_layers":[{"id":"osm","description":"","minzoom":12,"maxzoom":12,"fields":{}}]}
```

### Referencias

- [Quality analysis for OpenStreetMap - Mapbox](https://www.mapbox.com/blog/osm-qa-tiles/).
- [mapreduce vector tile processing - github.com/mapbox](https://github.com/mapbox/tile-reduce).