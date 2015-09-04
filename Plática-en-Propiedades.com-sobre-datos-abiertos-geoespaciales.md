## Zillow: Datos abiertos para que la gente encuentre una casa

Imagina que al ver un letrero de "Se vende" puedes sacar una app y encontrar el precio real y justo de mercado, y su proyección a futuro. Esto es Zillow. Una plataforma como algunas de nueva generación que toman de insumo la gran cantidad de datos que poco a poco abren gobiernos en el mundo.

La información existía allá fuera, Zillow sólo la presentó y procesó de manera distinta.

Censos, permisos de construcción, estadísticas de crimen, son algunas de las fuentes que utilizan.

La receta secreta es el Zestimate:  
1. que relaciona el valor de la casa con sus alrededores  
2. precios de venta del vecindario  
3. características físicas  
4. información de impuestos

**Referencias:**  
[Data into Dollars: Zillow Open Data for Your Open House](http://www.socrata.com/blog/data-dollars-zillow-open-data-open-house/)

**Apertura**  
En los últimos años ha quedado claro que el movimiento de Civic Hacking puede generar nuevos servicios y productos, ya que promueve la colaboración entre industrias, academia, y gobiernos de todos los niveles.

Es así que Zillow ha estado activo en la organización de Hackathons en colaboración con dependencias como el Departamento de Vivienda de EEUU y con universidades como UW.

Stan Humphries, economista en jefe de la empresa, asegura que en la filosofía de Zillow está practicar la transparencia de vuelta, es por eso que así como obtuvieron datos de manera libre, así son regresados a los usuarios; nunca han cobrado por el acceso a sus datos.

P. ej. el sitio de acceso a datos para investigación y el API:  
http://www.zillow.com/research/data  
http://www.zillow.com/howto/api/APIOverview.htm  

## El Zillow Mexicano

En México desde el 20 de febrero de 2015, toda la APF está obligada a publicar datos abiertos, según el ["Decreto por el que se establece la regulación en materia de Datos Abiertos”](http://www.dof.gob.mx/nota_detalle.php?codigo=5382838&fecha=20/02/2015). Lo mismo con la Información de Interés Nacional de INEGI, desde el 04 de Diciembre de 2014, con el [“ACUERDO por el que se aprueba la Norma Técnica para el acceso y publicación de Datos Abiertos de la Información Estadística y Geográfica de Interés Nacional”](http://dof.gob.mx/nota_detalle.php?codigo=5374183&fecha=04/12/2014).

Haremos el ejercicio de hacer un Zestimate rudimentario utilizando conjuntos de datos de censos de vivienda, económicos, y algunas variables de interés, como escuelas y movilidad.

**Nota:** En un escenario ideal, tendríamos precios de compra-venta, impuestos, e información catastral.

**Caso:** una pareja joven, buscando una zona con escuelas preescolares a walking-distance, ciclovías, y demografía con familias con niños chicos. Y con parques y entretenimiento sano cerca.

Intentaremos hacer un Zestimate rudimentario con:
- Fuentes oficiales
  - Censo de INEGI
  - DENUE de INEGI
  - Escuelas de SEP
- Fuentes no oficiales
  - OpenStreetMap
  - Foursquare

---

### 1. Extracción de Datos

1.1 Descargar datos de [datos.gob.mx](http://datos.gob.mx/)

Bajemos el Directorio Estadístico Nacional de Unidades Económicas del DF ([DENUE](http://busca.datos.gob.mx/#/conjuntos/directorio-estadistico-nacional-de-unidades-economicas-denue-por-entidad-federativa))

1.2 Importar datos a un DBMS

Vamos a importar los SHP a [postgresql](http://www.postgresql.org/).

```bash
➜ shp2pgsql -I -s 4326 -W LATIN1 DENUE_INEGI_1_09.shp denue_09 | psql -U georod -d gov
```

_Nota: tuvimos que especificar codificación -W LATIN1_

Probando, probando. ¿Cuántas unidades económicas hay en el DF?

```sql
SELECT count(*) FROM denue_09;
```
452347

Revisando el campo codigo_act, vemos que es una clave de actividad económica ([SCIAN](http://www3.inegi.org.mx/sistemas/SCIAN/scian.aspx)):

* 71 Servicios de esparcimiento culturales y deportivos, y otros servicios recreativos
* 712 Museos, sitios históricos, zoológicos y similares
* 7131 Parques con instalaciones recreativas y casas de juegos electrónicos
* 7139 Otros servicios recreativos (golf, boliche, marina)

Lugares de "esparcimiento cultural" por manzana en el DF:
```sql
SELECT cve_ent || cve_mun || cve_loc || ageb || manzana AS cvegeo
    , COUNT(*) AS frec
FROM denue_09
WHERE codigo_act LIKE '71%'
GROUP BY cve_ent, cve_mun, cve_loc, ageb, manzana;
```

**Referencias**  
* [Loading Data into PostGIS from the command line - OpenGeo Suite](http://suite.opengeo.org/4.1/dataadmin/pgGettingStarted/shp2pgsql.html)  
* [Diccionario de datos del DENUE](http://www3.inegi.org.mx/rnm/index.php/catalog/16/datafile/F3)  
* [Código de actividad económica (SCIAN)](http://www3.inegi.org.mx/sistemas/SCIAN/scian.aspx)   

---

### 2. Procesamiento de Datos

Para agregar la capa geopolítica, necesitamos procesar los datos del marco geoestadístico.

_Nota: SHP son pesados, filtraremos sólo campos de interés, y usaremos técnicas de compresión._

¿Qué tienen los Shapefiles?

```bash
➜ ogrinfo -so df_manzanas.shp -sql "SELECT * FROM df_manzanas"
```

De las variables POB* podemos obtener demografía, p. ej. POB4 significa "Población de 3 a 5 años"

_Nota: tomaremos el campo CVEGEO y POB4._

```bash
➜ ogr2ogr df_manzanas_pob4.shp df_manzanas.shp -sql "SELECT CVEGEO, POB4 FROM df_manzanas"
```

_Nota: pasamos de 40MB a 16MB, ahorita verán por qué es importante_

Si queremos hacer cosas fancy en Web, el formato por excelencia es [GeoJSON](http://geojson.org/), y si tenemos problemas de cantidad de información (exceso), comprimimos con [TopoJSON](https://github.com/mbostock/topojson/).

Y lo mejor es que puedes usar D3.js, para hacer cosas como

[![choropleth](https://camo.githubusercontent.com/0afefbc191693b8ecaea58cda0b587a908fc0174/687474703a2f2f64336a732e6f72672f65782f63686f726f706c6574682e706e67)](https://github.com/mbostock/d3/wiki/Gallery)

```bash
➜ topojson --out df_manzanas_pob4.simple.json --simplify -- df_manzanas_pob4.shp
```

35K!

Dammit, no se ve el mapa!

Dice [Mike Bostock](https://twitter.com/mbostock) que definamos el tamaño desde la conversión (aunque se podría hacer en el browser con transformaciones de D3). Hay que hacer brujería con los Shapefiles de INEGI: http://stackoverflow.com/questions/22081863/problems-converting-from-shape-to-topojson.  

```bash
➜  topojson --cartesian --height=480 --margin 20 --simplify --properties --out df_manzanas_pob4.simple.json -- df_manzanas_pob4.shp
```

625K sin variables
992K con las vars CVEGEO, POB4

[ver demos/d3/map.html](https://github.com/rodowi/geo-is-osm/blob/master/demos/d3/map.html)

**Referencias**
* [Manual de cartografía geoestadística - INEGI](http://www.inegi.org.mx/geo/contenidos/geoestadistica/doc/manual_cartografia_censal.pdf)
* [Diccionario de Datos del SCINCE - INEGI](http://www.inegi.org.mx/est/scince/scince2010.aspx?_file=/est/contenidos/Proyectos/ccpv/cpv2010/doc/diccionariodatosscince.pdf)  
* [Problems converting from shape to topojson - Stackoverflow](http://stackoverflow.com/questions/22081863/problems-converting-from-shape-to-topojson) 

---

### 3. Presentación

Para hacer un choropleth hay que saber la escala de nuestros datos

```bash
➜ csvstat df_entretenimiento.csv
  1. cvegeo
<type 'unicode'>
Nulls: False
Unique values: 4310
Max length: 16
  2. frec
<type 'int'>
Nulls: False
Min: 1
Max: 36
```

y de colores http://colorbrewer2.org

_Nota: csvstat es parte de las herramientas del [csvkit](https://csvkit.readthedocs.org/), altamente recomendado!_  

[ver demos/d3/choropleth.html](https://github.com/rodowi/geo-is-osm/blob/master/demos/d3/choropleth.html)

Más capas: escuelas preescolar

```sql
SELECT cve_ent || cve_mun || cve_loc || ageb || manzana AS cvegeo
    , COUNT(*) AS frec
FROM denue_09
WHERE codigo_act LIKE '61111%'
GROUP BY cve_ent, cve_mun, cve_loc, ageb, manzana;
```

Y se me olvidó el marco geoestadístico (que trae datos demográficos):
```bash
➜ shp2pgsql -I -s 4326 df_manzanas.shp df_manzanas | psql -U georod -d gov
```

_Nota: Hay 63239 manzanas en el DF_

---

### 4. Agreguemos una capa social más dinámica

#### 4.1 Foursquare

[¿Qué es foursquare?](https://foursquare.com/) 

Con Foursquare podemos medir el pulso de la actividad social de nuestras ciudades. Ve este video:
[Foursquare check-ins show the pulse of New York City and Tokyo](https://vimeo.com/62289901).

Explora el API en: https://developer.foursquare.com/docs/explore

¿Dónde hacen checkins mis amigos?  
https://api.foursquare.com/v2/checkins/recent?oauth_token=FOO&v=20150722

¿o dónde hay más cafés?  
https://api.foursquare.com/v2/venues/search?query=coffee&intent=browse&near=Mexico%20City&radius=20000&oauth_token=FOO&v=20150722

_Nota: debes tener un oauth_token válido para generar la petición._

Procesamos el JSON para formar un arreglo de coordenadas geográficas (lat,lng) de los checkins recientes
```bash
➜ cat 4SQ_recent.json | jq '[ .response.recent[].venue.location | {lat,lng} ]'
➜ json2csv -i 4SQ_recent_latlng.json -o 4SQ_recent_latlng.csv
```

Visualización rápida de los 50 checkins y su concentración: https://rodowi.cartodb.com/tables/table_4sq_recent_latlng/map

_Nota: uso [jq](http://stedolan.github.io/jq/manual/) para hacer operaciones sobre el JSON desde la línea de comandos._

#### 4.2 ¿Cómo combinamos georefs con las bases que tenemos con el marco geoestadístico?

Importamos a Postgres
```bash
gov=# COPY foursquare FROM '/geo-is-osm/data/4SQ_recent_latlng.csv' DELIMITER ',' CSV;
```

Con [ST_Contains](http://postgis.net/docs/manual-1.4/ST_Contains.html) de PostGIS podemos validar que una geometría (p. ej. una manzana de INEGI) contiene otra geometría (p. ej. un checkin de foursquare):

```sql
SELECT cvegeo, COUNT(*) AS frec
FROM (SELECT * FROM foursquare) AS f
JOIN df_manzanas ON
ST_Contains(geom, 
  ST_GeomFromText('POINT(' || f.lng || ' ' || f.lat || ')', 4326)
)
GROUP BY cvegeo
```

**Referencias**  
- http://postgis.net/docs/manual-1.4/ST_Contains.html
- http://postgis.net/docs/ST_GeomFromText.html
- http://stackoverflow.com/questions/2987433/how-to-import-csv-file-data-into-a-postgres-table

---

### 5. Conclusiones 

Con diferentes fuentes de información oficiales y no oficiales podemos calcular la relevancia de una región de la ciudad para cierta población, en una [función zestimate ficticia](https://github.com/rodowi/geo-is-osm/blob/master/demos/d3/choropleth.html#L65). Esto nos podría servir para calcular desde valor inmobiliario hasta generar mejor planeación urbana. 

Estas mismas recetas pueden servir para incorporar otras fuentes como Twitter, precio de venta y renta de sitios de inmobiliarias, catastro, y OpenStreetMap. 

Checa las otras referencias de esta Wiki para darte más ideas.

---

### 5. UPDATES 

Encontré un proyecto similar a lo mencionado aquí, se llama [Place I live](https://placeilive.com) que genera rankings de vecindarios.  