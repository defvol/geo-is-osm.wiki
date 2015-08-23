Aquí describo mi experiencia en el proceso de generar animaciones de las ediciones históricas de OpenStreetMap. Un ejemplo muy bueno es [esta animación que hizo Mapbox de los primeros 10 años de OpenStreetMap](https://www.mapbox.com/ten-years-openstreetmap/). En este tutorial generaré un GIF histórico de las ediciones de OpenStreetMap mes a mes de Santiago de Chile para [State of the Map LatAm 2015](http://sotm.openstreetmap.cl/).

¿Qué necesitamos?
- [Datos históricos](http://wiki.openstreetmap.org/wiki/Planet.osm/full): En planet.openstreetmap.org encuentras históricos de los planet files.
- [Osmium](https://github.com/osmcode/osmium-tool): Conjunto de librerías y utilerías para trabajar con datos de OSM, p. ej. recortar los archivos osm por tiempo y región. 
- [Postgres/PostGIS](https://github.com/rodowi/geo-is-osm/wiki/Referencias#manejadores-de-bases-de-datos-dbms): Un DBMS con capacidades geoespaciales para importar, filtrar, y extraer los datos de OSM.
- [Mapnik](http://wiki.openstreetmap.org/wiki/Mapnik): La librería para generar mapas.

