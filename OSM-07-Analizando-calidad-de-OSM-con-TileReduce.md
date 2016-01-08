En [02](https://github.com/rodowi/geo-is-osm/wiki/OSM-02-Analizando-OpenStreetMap-con-PostGIS) y [03](https://github.com/rodowi/geo-is-osm/wiki/OSM-03-%C2%BFQu%C3%A9-puedo-encontrar-en-OpenStreetMap%3F) revisamos como hacer análisis de los datos de OSM usando PostGIS. Ahora mostraré cómo hacerlo sobre [Vector Tiles](https://www.mapbox.com/developers/vector-tiles/) usando [TileReduce](https://www.mapbox.com/blog/tile-reduce-3/) y [OSM QA Tiles](http://osmlab.github.io/osm-qa-tiles/).

La ventaja es que con unas [pocas líneas de Javascript podemos hacer queries en todo el mundo](https://github.com/mapbox/tile-reduce/blob/master/examples/count/count.js).

### Referencias

- [Quality analysis for OpenStreetMap - Mapbox](https://www.mapbox.com/blog/osm-qa-tiles/).
- [mapreduce vector tile processing - github.com/mapbox](https://github.com/mapbox/tile-reduce).