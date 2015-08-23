Aquí describo mi experiencia en el proceso de generar animaciones de las ediciones históricas de OpenStreetMap. Un ejemplo muy bueno es [esta animación que hizo Mapbox de los primeros 10 años de OpenStreetMap](https://www.mapbox.com/ten-years-openstreetmap/). 

En este tutorial generaré un GIF histórico de las ediciones de OpenStreetMap mes a mes de Santiago de Chile para [State of the Map LatAm 2015](http://sotm.openstreetmap.cl/).

![Ediciones de OSM en Santiago de Chile](https://raw.githubusercontent.com/rodowi/geo-is-osm/863d36b2b80cad401ef294c5fb15765dd389c475/images/osm-santiago-2007-2015.gif) 

### ¿Qué necesitamos?
- [Muchas herramientas y librerías](https://github.com/rodowi/geobox): Lo más sencillo (si no usas Linux) es bajar una Máquina Virtual configurada para la mayoría de las herramientas GIS. En [rodowi/geobox](https://github.com/rodowi/geobox) verás un fork de una [Vagrant box](https://www.vagrantup.com/) que estoy utilizando para todos estos ejercicios; contiene Ubuntu 12.04 con la mayoría de las herramientas instaladas y listas para utilizarse.
- [Datos históricos](http://wiki.openstreetmap.org/wiki/Planet.osm/full): En planet.openstreetmap.org encuentras históricos de los planet files.
- [Osmium](https://github.com/osmcode/osmium-tool): Conjunto de librerías y utilerías para trabajar con datos de OSM, p. ej. recortar los archivos osm por tiempo y región. 
- [Postgres/PostGIS](https://github.com/rodowi/geo-is-osm/wiki/Referencias#manejadores-de-bases-de-datos-dbms): Un DBMS con capacidades geoespaciales para importar, filtrar, y extraer los datos de OSM.
- [Mapnik](http://wiki.openstreetmap.org/wiki/Mapnik): La librería para generar mapas.
- [Hojas de estilos para mapas](https://github.com/openstreetmap/mapnik-stylesheets): Las hojas de estilo oficiales están siendo reemplazadas por [CartoCSS](https://github.com/gravitystorm/openstreetmap-carto).

### Todo en una caja: osm-history-render

[@MaZderMind](https://github.com/MaZderMind) desarrolló una serie de herramientas para automatizar el flujo de trabajo con las herramientas mencionadas anteriormente. Con [osm-history-renderer](https://github.com/MaZderMind/osm-history-renderer) puedes importar datos históricos a Postgres y generar imágenes de una región particular en algún momento del tiempo.

El tutorial de [osm-history-renderer](https://github.com/MaZderMind/osm-history-renderer/blob/master/TUTORIAL.md) es bastante claro y bueno. Sólo haré un par de observaciones para resolver problemas en el proceso.

*Nota: asumiré que estamos usando una máquina con las características de la [geobox](https://github.com/rodowi/geobox).*

##### 1. Instalar dependencias que no tiene la [geobox](https://github.com/rodowi/geobox).

```bash
sudo apt-get update
sudo apt-get install doxygen clang libgeos-dev libgeos++-dev libsparsehash-dev \
    subversion postgresql-contrib-9.1 python-dateutil
```

##### 2. Preparar datos históricos de una región

Primero hay que descargar los históricos de sudamérica. Lo más rápido es utilizar los del mismo MaZderMind de su [repositorio de continentes](http://osm.personalwerk.de/full-history-extracts/latest/continents/). El último _snapshot_ es del 20 de enero de 2015.

Para exportar la región de Santiago de Chile del continente, es necesario configurar un splitter.config con los siguientes datos: `santiago.osh.pbf BBOX -70.81,-33.60,-70.46,-33.25`.

##### 3. Importar a Postgres

Si utilizamos la [geobox](https://github.com/rodowi/geobox) ya existe un rol `vagrant` por lo tanto `sudo -u postgres createuser $USER` no será necesario. 

##### 4. Hacer un GIF con todos los snapshots generados 

Con las imágenes generadas por render-animation.py podemos hacer un GIF como el mostrado inicialmente.

```bash
✗ mogrify -format jpg *.png
✗ mogrify -resize 50% *.jpg
✗ convert -delay 25 -loop 0 *.jpg anim-jpgs.gif
✗ gifsicle --colors 256 -O3 anim-jpgs.gif -o anim-jpgs-optim.gif
```
_Nota: para reducir el tamaño de 1.5M a 700K, transformo PNGs a JPGs y reduzco el tamaño en 50%._
