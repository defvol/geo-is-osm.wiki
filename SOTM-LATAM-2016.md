
# Geospatial Analysis in OSM with JavaScript

_Workshop presented at [State of the Map LATAM 2016](http://state.osmlatam.org/), originally titled 'Análisis geoespacial en OSM con JavaScript'_

# Content

1. Intro
2. Tools for the job
3. Live demo
4. Hands-on exercises
5. Next steps

## Intro

- I'm Rodolfo Wilhelmy ([@rodowi](https://github.com/rodowi)) and I work as engineer at Mapbox.
- At Mapbox we build platforms on top of OpenStreetMap to provide the 'geo' in your app, from beautiful customized maps to geocoding and navigation.
- We work in the open with the OpenStreetMap community to create the best map, and we build open source tools to push our mapping efforts to the next level.

So, why this talk? Why use JavaScript instead of PostGIS or other well-tested GIS platforms?
  - **Easier**: JS is easier for anyone to learn and use.
  - **Browser**: Run queries in the browser (you can skip a backend setup).
  - **Faster**: You can stream massive datasets and run fast computations by means of nodejs streams and map-reduce algorithms (on any computer).

Check [postgis_wizardry.md](https://gist.github.com/rodowi/9966926) for a collection of PostGIS scripts to find intersections, closest points, and computational geometry that we will tackle with a few lines of code in JavaScript.

## Tools for the job

1. Turf.js: for geospatial analysis
2. TileReduce: to run scalable distributed spatial analysis

### Turf.js

> geospatial-analysis: a large family of tasks like ‘calculating area and distance’ and ‘joining points to polygons’ that enable people to see new facets of their data. Spatial analysis is used in every industry: to find the nearest coffee shop, calculate travel time, and show regional statistics for utility usage. It’s also a huge part of GIS, where many problems are solved with spatial analysis.

https://www.mapbox.com/help/intro-to-turf/

Turf likes GeoJSON

```js
var nullIsland = {
  type: 'Feature',
  geometry: {
    type: 'Point',
    coordinates: [0, 0]
  },
  properties: {
    name: 'Null Island'
  }
};

var oneMileOut = turf.buffer(nullIsland, 1, 'miles');
```

Turf builds GeoJSON

```js
var line = turf.linestring([[0, 0], [1, 1]], { name: 'line' });
```

Many methods
- centroid
- distance
- intersect
- filter

Using turf in the browser

```html
<script src='https://api.mapbox.com/mapbox.js/plugins/turf/v2.0.2/turf.min.js'></script>
```

Demo: compute area of a random geojsonio polygon

### TileReduce

> TileReduce is a geoprocessing library that implements MapReduce to let you run scalable distributed spatial analysis using JavaScript and Mapbox Vector Tiles. TileReduce coordinates tasks across all available processors on a machine, so your analysis runs lightning fast.

Highlights:

* Splits the problem into smaller regions (divide-and-conquer on tiles).
* Runs a map function on each tile.
* Leverages multi-core machines.

So, how large is a tile? Check this
[tile grid](http://rclark.github.io/L.TileGridLayer/example/) to get an idea.

Demo: count length of all roads in Mexico

```js
if (feature.properties.highway && feature.geometry.type === 'LineString') {
  lengthOfRoads += turf.lineDistance(feature)
}
```

```bash
% ./index.js
Starting up 4 workers... Job started.
Processing tile coords from "osmdata" source.
22803 tiles processed in 16s.
Length of all roads: 617964.3081136671 KM
```

Demo: area of all buildings in Mexico

```js
if (feature.properties.building && feature.geometry.type === 'Polygon') {
  areaOfBuildings += turf.area(feature)
}
```

```bash
./index.js
Starting up 4 workers... Job started.
Processing tile coords from "osmdata" source.
22803 tiles processed in 16s.
Total area of buildings: 182847793.83133802 M^2
```

### References

- [Turf.js documentation](http://turfjs.org/)
- [Intro to Turf](https://www.mapbox.com/help/intro-to-turf/)
- [Analysis with Turf](https://www.mapbox.com/help/analysis-with-turf/)
- [TileReduce on GitHub](https://github.com/mapbox/tile-reduce)
- [geojson.io](http://geojson.io/)
- [OSM QA Tiles](https://www.mapbox.com/blog/osm-qa-tiles/)

## Live Demo

Where to map in Mexico?

features / [population](http://datos.gob.mx/busca/dataset/cartografia-censo-de-poblacion-y-vivienda-2010)

Where features could be counted as building or POI density, like http://osm-analytics.org.

External sources:
- DENUE (economic census)
- ogr2ogr
- tippecanoe
- Small OSM extract
- osmtogeojson

```bash
% ogr2ogr -f 'GeoJSON' DENUE_INEGI_02_.json DENUE_INEGI_02_.shp
% tippecanoe -o DENUE_INEGI_02_.mbtiles DENUE_INEGI_02_.json -l denue
% ./where.js
```

## Hands-on exercises

### Turf.js

_Find the distance between these two states (polygons)_

Baja California and Quintana Roo

Dataset: https://github.com/rodowi/marco/blob/master/estados.min.geojson

_Which are the two closest ports to the hurricane?_

Hurricane AMANDA (EP012014) Advisory #13 (120H forecast) a las 1:00 AM PDT Fri May 30, 2014

POINT(-110.6 18.4)

_Calculate the area of Biblioteca Mário de Andrade_

[Biblioteca on OSM](https://www.openstreetmap.org/way/48661210)

_Which state am I clicking at?_

[Geopolitical polygons](https://twitter.com/lucks17/status/778986641130070017)

_Bonus: calculate the length of all roads in Baja from a GeoJSON file_

Extracting highways on a bounding box from QA tiles for Mexico:

```bash
% mbslice --quiet --bbox '[-118.13,22.02,-109.03,32.95]' --filters '["has","highway"]' mexico_20161116.mbtiles > baja-highways_20161116.json
```

Building FeatureCollection for inspection:
```bash
% cat baja-highways.json | nd-geojson > baja-highways.geojson
% ls -lh
-rw-r--r--  1 rodowi  staff    54M Nov 23 19:22 baja-highways.geojson
```

54M! Better use TileReduce.

### TileReduce

Prerequisites:

- [Get QA tiles](http://osmlab.github.io/osm-qa-tiles/country.html) for a country. You can use [rodowi/mbslice](https://github.com/rodowi/mbslice) to cut a smaller region or feature subset to iterate faster.

_1. Count the length of all primary roads_

_2. Find unconnected places in your region_

## Next steps:

- For a deep dive on how we use these tools everyday on OSM, join [@rub21](https://github.com/rub21)'s workshop tomorrow at 10 AM.
- Stay in touch, follow [@mapbox](https://twitter.com/mapbox) on Twitter.
