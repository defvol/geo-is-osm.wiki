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

```json
{
  "Layer": [
    {
      "Datasource": {
        "file": "ne_10m_admin_0_countries/ne_10m_admin_0_countries.shp",
        "srid": "4326",
        "type": "shape"
      },
      "extent": [-180, -90, 180, 90],
      "geometry": "polygon",
      "id": "world",
      "name": "world",
      "srs": "+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs"
    }
  ],
  "Stylesheet": [
    "world.mss"
  ],
  "format": "png",
  "name": "Hola mundo!"
}
```

En Mapnik, algo más complicado como se puede ver en [demos/cartocss/world.xml](https://github.com/rodowi/geo-is-osm/blob/master/demos/cartocss/world.xml).

### Algunas referencias 
- [Rendering OpenStreetMap Data using Mapnik](http://www.slideshare.net/jones139/rendering-openstreetmap-data-using-mapnik)  
- [CartoCSS ✍ stylesheets for maps](http://www.macwright.org/presentations/carto-foss4g/)  