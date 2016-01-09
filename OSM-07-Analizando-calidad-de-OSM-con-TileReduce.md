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

## 2 Ejecuta queries utilizando TileReduce

Para utilizar [TileReduce](https://github.com/mapbox/tile-reduce) necesitas tener [instalado Node.js](https://nodejs.org/en/download/) en tu computadora.

Un script de TileReduce generalmente se compone de index.js donde se inicializan las rutinas y se invocan las operaciones de TileReduce.

En el siguiente ejemplo se muestra `index.js` con una operación TileReduce que ejecutará el código `map.js` por cada Tile encontrado en el cuadrante [-115.55, 32.55, -115.34, 32.67] con zoom 12 dentro del archivo `mexico.mbtiles`. Para mayor información en este paradigma de distribución de procesamiento, revisa el artículo sobre [MapReduce en Wikipedia](https://es.wikipedia.org/wiki/MapReduce).

_index.js_
```javascript
tileReduce({
  bbox: [-115.55, 32.55, -115.34, 32.67],
  zoom: 12,
  map: path.join(__dirname, '/map.js'),
  sources: [
    {
      name: 'osmdata',
      mbtiles: path.join(__dirname, 'mexico.mbtiles'),
      layers: ['osm']
    }
  ]
})
.on('reduce', function(result) {
  count += result;
})
.on('end', function(error) {
  console.log('Encontré ' + count);
});
```

_map.js: cuenta edificios_
```javascript
module.exports = function(data, tile, writeData, done) {
  var count = 0;

  var osmLayer = data.osmdata.osm;

  osmLayer.features.forEach(function(element, index, array) {
    if (element.properties.hasOwnProperty('building')) count ++;
  });

  done(null, count);
};
```

Si todo sale bien, deberá arrojar de resultado 894 edificios (al 6 de Enero de 2016).

Es importante saber la estructura de datos dentro del parámetro `data` que recibe la función `map`. Los datos vienen anidados en fuente (source), capas (layers) y geometrías (un feature en [GeoJSON](http://geojson.org/)).

```javascript
{ osmdata: { osm: { type: 'FeatureCollection', features: [Object] } } }
```

_feature[n]_
```javascript
{ type: 'Feature',
  geometry:
   { type: 'Point',
     coordinates: [ -100.70782363414764, 20.86188462899412 ] },
  properties:
   { _osm_node_id: 3389266397,
     _version: 1,
     _changeset: 29329957,
     _uid: 1885897,
     _user: 'Trinker',
     _timestamp: 1425820234,
     name: 'Alcocer Parking',
     access: 'private',
     amenity: 'parking' } }
```

Para información al día, revisa la documentación (y código) del repositorio [github.com/mapbox/tile-reduce](https://github.com/mapbox/tile-reduce) ya que el código cambia constantemente. Esta artículo está actualizado a Enero del 2016.

Si quieres ver un ejemplo más completo checa [rodowi/tilestat](https://github.com/rodowi/tilestat).

## Referencias

- [Quality analysis for OpenStreetMap - Mapbox](https://www.mapbox.com/blog/osm-qa-tiles/).
- [mapreduce vector tile processing - github.com/mapbox](https://github.com/mapbox/tile-reduce).