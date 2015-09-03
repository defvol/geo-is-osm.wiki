Una de las cosas que más me sorprenden de la comunidad de OpenStreetMap es la creatividad y calidad de diseño que tienen para desarrollar mapas. Por ejemplo, ver los [mapas de Stamen](http://mapstack.stamen.com).

En este tutorial exploraré el proceso de generación de mapas con estilo propio, desde las piezas que generan este flujo de trabajo, hasta herramientas más completas que integran todo el proceso.

![DF high roads and cycleways at zoom 15](https://raw.githubusercontent.com/rodowi/geo-is-osm/master/images/highroads-cycles-df-z15.png)

### ¿Qué necesitamos?
- [Mapnik](http://wiki.openstreetmap.org/wiki/Mapnik): La librería para generar mapas.
- [CartoCSS](http://wiki.openstreetmap.org/wiki/CartoCSS): Un pre-procesador que permite generar complejos XML de Mapnik escribiendo código similar a CSS.
- [Extractos de OSM](https://mapzen.com/data/metro-extracts): La gente de Mapzen hace disponible extractos de muchas ciudades del mundo, lo cual es muy conveniente para descargar datos de manera rápida sin tener que pasar por el proceso de bajar archivos OSM completos y hacer cortes y filtros con diferentes herramientas.

_Nota: Como mencioné en el tutorial anterior, mi recomendación es cargar la máquina virtual [rodowi/geobox](https://github.com/rodowi/geobox) para trabajar en un ambiente con todas las herramientas instaladas._

### Todo en una caja: Tilemill

El equipo de [Mapbox](https://www.mapbox.com/) creó una herramienta llamada [Tilemill](https://github.com/mapbox/tilemill) que facilita y automatiza el proceso de generación de estilos y tiles personalizados de una manera intuitiva.

Al final del tutorial, regresaremos a esta herramienta. Por lo pronto trabajaremos con las piezas aisladas para entender cada parte del flujo de trabajo.

### Primeros mapas con CartoCSS y Mapnik

_Nota: asumiré que estamos usando una máquina con las características de la geobox._

Si no has instalado [CartoCSS](https://github.com/mapbox/carto):
```bash
npm install -g carto
```

_Nota: En [demos/cartocss](https://github.com/rodowi/geo-is-osm/tree/master/demos/cartocss) encontrarás el código y las instrucciones para correr los demos de este tutorial._

##### ¿Cómo es el "Hola mundo!"?

En CartoCSS:

```cartocss
Map { background-color: #99b3cc;}

@land: #f0f1eb;

#world {
    line-color: black;
    line-width: 1;
    polygon-fill: @land;
    [ISO_A2='MX'] {
        polygon-fill: darken(@land, 10%);
    }
}
```
Agregando un world.mml como el mostrado en [demos/cartocss/world.mml](https://github.com/rodowi/geo-is-osm/blob/master/demos/cartocss/world.mml).

En cambio, Mapnik utiliza XML, lo cual lo hace algo más complicado, extenso y repetitivo como se puede ver en [demos/cartocss/world.xml](https://github.com/rodowi/geo-is-osm/blob/master/demos/cartocss/world.xml).

##### ¿Cómo generamos el mapa entonces?

Traducimos el CartoCSS a un XML para Mapnik:

```bash
carto world.mml > world.xml
```

Generamos una imagen a partir de este XML:

```bash
nik2img.py world.xml world.png
```

_Nota: Encontrarás más detalle sobre la ejecución de los comandos y los demos en el README.md de [demos/cartocss](https://github.com/rodowi/geo-is-osm/tree/master/demos/cartocss)._

##### Capas y estilos

Simplemente con echarle un ojo a la [documentación introductoria de CartoCSS](https://github.com/mapbox/carto) queda clara la superioridad contra los XML. Estamos hablando de menos etiquetas, estilos anidados, variables, etc.

Pero bueno en general, tanto en Mapnik como CartoCSS, podemos integrar varias capas de información para hacer mapas más completos.

Los [extractos de Mapzen](https://mapzen.com/data/metro-extracts) son una buena fuente para probar con diferentes capas de OSM.

P. ej. edificios y calles.

Versión cortada del código:
```json
"Layer": [
  {
    "Datasource": {
      "file": "santiago_chile/santiago_chile_osm_roads.shp",
    },
    "geometry": "linestring",
    "id": "roads",
  },
  {
    "Datasource": {
      "file": "santiago_chile/santiago_chile_osm_buildings.shp",
    },
    "geometry": "polygon",
    "id": "buildings",
  }
],
"Stylesheet": [
  "roads.mss",
  "buildings.mss"
]
```

Archivo completo en [demos/cartocss/roads+buildings.mml](https://raw.githubusercontent.com/rodowi/geo-is-osm/master/demos/cartocss/roads%2Bbuildings.mml)

![Edificios y calles](https://raw.githubusercontent.com/rodowi/geo-is-osm/master/demos/cartocss/roads%2Bbuildings.png)

Es importante tener como referencia los features y etiquetas para identificar los atributos a modificar. La referencia es la Wiki de OSM en [Map Features](https://wiki.openstreetmap.org/wiki/Map_Features#Building).

##### Tipografías y etiquetas

Para agregar textos basta con definir los atributos 'text-' y encontrar la propiedad que tiene el texto, en el caso de los extractos de Mapzen es 'name'. Para mejorar la lectura de los textos es muy útil la propiedad 'text-halo-fill' que genera un blur alrededor del texto y el z-index.

```cartocss
#roads[type='motorway']::z1 {
  text-name: [name];
  text-face-name: 'DejaVu Sans Condensed';
  text-size: 11;
  text-fill: white;
  text-halo-fill: fadeout(black, 30%);
  text-halo-radius: 2.5;
}
```

Si mapnik arroja error de que no encontró la tipografía (font) 

Identifica la ruta a las tipografías y las que están registradas en Mapnik:
```bash
python -c "import mapnik;print mapnik.fontscollectionpath"
python -c "from mapnik import FontEngine as e;print '\n'.join(e.instance().face_names())"
```

Ver [UsingCustomFonts de Mapnik](https://github.com/mapnik/mapnik/wiki/UsingCustomFonts).

### Mapas viales con [HighRoad](https://github.com/migurski/HighRoad)

[HighRoad](https://github.com/migurski/HighRoad) es una serie de scripts que generan vistas sobre una base de datos Postgresql con tablas generadas por osm2pgsql. Estas vistas simplifican la extracción de información para niveles de zoom y tipos de vialidades, que resultan muy prácticas para renderear mapas de movilidad.

##### 1. Descargamos e importamos el archivo OSM de México a Postgres

```bash
wget -O mexico-20150831.osm.pbf http://download.geofabrik.de/north-america/mexico-latest.osm.pbf 
osm2pgsql --database gis --hstore mexico-20150831.osm.pbf
```

_Nota: asumo que ya tienes una base en Postgres lista para importar datos de OSM, si no, revisa [wiki/OSM-02-Analizando-OpenStreetMap-con-PostGIS](https://github.com/rodowi/geo-is-osm/wiki/OSM-02-Analizando-OpenStreetMap-con-PostGIS)._  

Durante el proceso me topé con el error `Couldn't open style file '/usr/share/default.style'` usando la geobox. Lo solucioné descargando el default.style y depositándolo en la ubicación default de osm2pgsql. También se puede especificar una ruta explícita para el estilo con `-S`:

```bash
sudo wget https://raw.githubusercontent.com/openstreetmap/osm2pgsql/master/default.style -P /usr/share 
osm2pgsql --database osm --hstore santiago_chile/santiago_chile.osm
```

Si surge el problema de 'nocolumn' se debe a que osm2pgsql no está al día. Ver https://github.com/openstreetmap/osm2pgsql/commits/master/default.style y https://github.com/rodowi/geobox/issues/13.

Revisa [Osm2pgsql#Import_style en la Wiki de OSM](http://wiki.openstreetmap.org/wiki/Osm2pgsql#Import_style) para mayor información. Se resuelve utilizando [un default.style más viejo](https://github.com/openstreetmap/osm2pgsql/commit/8e8bbaab21ad6e5280e6c4936a957b147dafeef1#diff-1c6d1329105f82f6e02361cb03a7d0aa) o utilizando la versión más reciente de geobox.

##### 2. Ejecuta el script de inicio de HighRoad

```bash
psql -U gisuser -h localhost -f high_road_views-setup.pgsql gis 
```

##### 3. Renderea un mapa centrado en el Castillo de Chapultepec

Modifica `mapnik-render.py`:

```python
defaults = {
    'fonts': 'fonts',
    'stylesheet': 'style.xml',
    'location': (19.420701687030153, -99.18118000030518),
    'zoom': 12,
    'size': (1024, 768),
    'output': 'out.png'
}
```

Y corre el script:

```bash
cascadenik-compile.py style.mml style.xml 
python mapnik-render.py
```

![DF high roads at zoom 12](https://raw.githubusercontent.com/rodowi/geo-is-osm/master/images/highroads-df-z12.png)

El script utiliza [Cascadenik](https://github.com/mapnik/Cascadenik/wiki/Cascadenik) un preprocesador similar a CartoCSS. Para revisar las diferencias entre ambos ve a la [wiki de carto](https://github.com/mapbox/carto/wiki/Differences-With-Cascadenik). Es probable que requieras instalar dependencias con `pip install` como pyproj, [Pyllow](http://stackoverflow.com/questions/8863917/importerror-no-module-named-pil), ModestMap, y [Cascadenik](https://github.com/mapnik/Cascadenik/blob/master/INSTALL.md). También tendrás que actualizar las credenciales de acceso a Postgres en el style.mml.

Si queremos agregar una capa de rutas de bicicleta, basta con agregar una nueva capa.

_style.mml_
```xml
<Layer id="pedcycle" srs="&epsg900913;">
  ...
  <Parameter name="table">
    (SELECT way FROM planet_osm_line WHERE highway IN 
      ('footpath', 'track', 'footway', 'steps', 'pedestrian', 'path', 'cycleway')
    ) AS pedcycle
  </Parameter>
</Layer>
```

_stylesheet.mss_
```cartocss
#pedcycle[zoom>=13] {
  line-width: 1.5;
  line-color: #7de077;
} 
```

```bash
% cascadenik-compile.py style.mml style.xml; python mapnik-render.py
```

y compilamos para lograr una imagen como la del inicio de este tutorial.

### Algunas referencias 
- [Sobre estilo en mapas](https://github.com/rodowi/geo-is-osm/wiki/Referencias#estilo)  
- [Map Features - OpenStreetMap](https://github.com/rodowi/geo-is-osm/wiki/Referencias#openstreetmap)  
- [Herramientas](https://github.com/rodowi/geo-is-osm/wiki/Referencias#herramientas)  