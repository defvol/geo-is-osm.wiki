Una de las cosas que más me sorprenden de la comunidad de OpenStreetMap es la creatividad y calidad de diseño que tienen para desarrollar mapas. Por ejemplo, ver los [mapas de Stamen](http://mapstack.stamen.com).

En este tutorial exploraré el proceso de generación de mapas con estilo propio, desde las piezas que generan este flujo de trabajo, hasta herramientas más completas que integran todo el proceso.

**TODO: agregar imagen**

### ¿Qué necesitamos?
- [Mapnik](http://wiki.openstreetmap.org/wiki/Mapnik): La librería para generar mapas.
- [CartoCSS](http://wiki.openstreetmap.org/wiki/CartoCSS): Un pre-procesador que permite generar complejos XML de Mapnik escribiendo código similar a CSS.
- [Extractos de OSM](https://mapzen.com/data/metro-extracts): La gente de Mapzen hace disponible extractos de muchas ciudades del mundo, lo cual es muy conveniente para descargar datos de manera rápida sin tener que pasar por el proceso de bajar archivos OSM completos y hacer cortes y filtros con diferentes herramientas.

_Nota: Como mencioné en el tutorial anterior, mi recomendación es cargar la máquina virtual [rodowi/geobox](https://github.com/rodowi/geobox) para trabajar en un ambiente con todas las herramientas instaladas._

**Estilos libres**  
- http://maps.stamen.com

**Referencias** 
- [Rendering OpenStreetMap Data using Mapnik](http://www.slideshare.net/jones139/rendering-openstreetmap-data-using-mapnik)