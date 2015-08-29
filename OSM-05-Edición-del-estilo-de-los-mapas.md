Una de las cosas que más me sorprenden de la comunidad de OpenStreetMap es la creatividad y calidad de diseño que tienen para desarrollar mapas. Por ejemplo, ver los [mapas de Stamen](http://mapstack.stamen.com).

En este tutorial exploraré el proceso de generación de mapas con estilo propio, desde las piezas que generan este flujo de trabajo, hasta herramientas más completas que integran todo el proceso.

**TODO: agregar imagen**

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

### Algunas referencias 
- [Rendering OpenStreetMap Data using Mapnik](http://www.slideshare.net/jones139/rendering-openstreetmap-data-using-mapnik)  
- [CartoCSS ✍ stylesheets for maps](http://www.macwright.org/presentations/carto-foss4g/)  
- [Map Features - OpenStreetMap](https://wiki.openstreetmap.org/wiki/Map_Features)  
- [Carto Documentation](https://github.com/mapbox/carto/blob/master/docs/latest.md)  
- [boundingbox.info](http://boundingbox.info/)  