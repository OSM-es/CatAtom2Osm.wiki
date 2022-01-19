# Estructura del programa

Apuntes (incompletos) sobre el programa.

## Dependencias

En 1.8.0

    __main__
      |-- (r)eport
      |-----'-- (c)onfig
      |-----------'-- c(o)mpat
      |-- app -> c, o
      |     |-- cdau    -> c, o, r, d, l
      '-----|-- catatom -> c, o, r
            |-----|-- overpass
            |     |-----'--(d)ownload
            |-----|-- (l)ayer   -> c, r
            |     '-----|-- hgwnames -> c, o
            |           |-- qgiscompat
            |           |-- translate -> c
            |-- osmxml  |  -> c, o
            |-----'--- osm
            |-- csvtools -> c
            '-- qgiscompat

Propuesta para 2.0.0

    __main__
      |-- (r)eport
      |-----'-- (c)onfig
      |-- app -> c
      |     |-- cdau    -> c, r, d, l
      '-----|-- catatom -> c, r
            |-----|-- overpass
            |     |-----'--(d)ownload
            |-----|-- (l)ayer   -> c, r
            |     '-----|-- hgwnames -> c
            |           |-- translate -> c
            |-- osmxml  |  -> c
            |-----'--- osm
            '-- csvtools -> c

## __main__.py
Punto de entrada al programa.

Importa `compat`, `setup`, `report`, `catatom` y `app`. Recoge en `options` los
argumentos de programa. Procesa las más sencillas con `catatom.list_municipalities`
o `catatom.Reader.download`. El resto con `app.CatAtom2Osm.run`.

## compat.py
Métodos accesorios para compatibilidad entre distintos sistemas operativos y versiones de python. Obsoleto en 2.0.0

## config.py
Preferencias de la aplicación, configura el logger y la internacionalización.

## report.py
### class Report
Recoge datos para elaborar un informe de resultados de la ejecución.
Usado extensamente en `app`, `cdau`, `layer` y `catatom`.

## catatom.py
### clase Reader
Descargar y leer los archivos del servicio ATOM de Catastro. Usado en `__main__` y `app`.

Se inicializa con el código del municipio. El método `download` descarga los archivos zip indicándole el nombre de la capa. El método `read` llama a `download` si es necesario, lee tanto zip como gml y devuelve una capa de qgis.

## app.py
### class CatAtom2Osm
Esta clase es la aplicación en sí y controla el [proceso de conversión de datos](https://wiki.openstreetmap.org/wiki/ES:Catastro_espa%C3%B1ol/Importaci%C3%B3n_de_edificios/Conversi%C3%B3n_de_datos#Proceso_de_conversi.C3.B3n_de_los_datos)

Se inicializa con una ruta de trabajo y un conjunto de opciones (parámetros de la línea de comandos). El punto de entrada del proceso es `run` o `create_and_run`.

Métodos:

* `list_zones` opción --list-zones.
* `add_comments` opción -c --comment.
* `get_zoning` lee los archivos de zonificación (urbana y rústica). Llama a `cat.get_boundary` para obtener el área a usar en consultas overpass y otros datos adicionales. 
* `process_zoning` limpieza y simplificación de la capa. Necesario para generar el zoning.geojson.
* `get_building` lee los edificios, partes y piscinas, hace llamadas a 'ConsLayer.get_labels' para generar el índice cons_labels.csv que reparte los edificios por zona. Aquí es necesario tener las zonas de todo el municipio para que no se queden edificios sin asignar o que salgan en distintas zonas. 
* `merge_address` traslada las etiquetas desde los nodos de la capa de direcciones a la de edificios. Primero traslada todas las entradas asociadas al contorno del edificio/s por la referencia. Si no hay entradas y la dirección es única la pone en el propio edificio. `move_address` tiene que haber eliminado los edificios múltiples para este caso.
* TODO: continuar 

## layer.py
Módulo donde se realiza todo el geoprocesado.

### clases Point y Geometry
Algunas herramientas útiles para trabajar con `Qgs2DPoint` y `QgsGeometry`.

### BaseLayer(QgsVectorLayer)
El método más importante es `append` que se usa para transferir datos entre capas GML (sólo lectura y acceso directo) y SHP (escritura y acceso con índices). El formato SHP se mostró tras varias pruebas como el más rápido, incluso frente a capas en memoria. `to_osm` transforma los datos al modelo de OSM. 

### PolygonLayer(BaseLayer)
Métodos `explode_multi_parts` para [separar edificios multiparte](https://wiki.openstreetmap.org/wiki/ES:Catastro_espa%C3%B1ol/Importaci%C3%B3n_de_edificios/Conversi%C3%B3n_de_datos/Programa/Especificaciones#Algoritmo_para_separar_edificios_multiparte),
`layer.PolygonLayer.delete_invalid_geometries` para [eliminar geometrías no válidas](https://wiki.openstreetmap.org/wiki/ES:Catastro_espa%C3%B1ol/Importaci%C3%B3n_de_edificios/Conversi%C3%B3n_de_datos/Programa/Especificaciones#Geometr.C3.ADas_no_v.C3.A1lidas),
`layer.PolygonLayer.topology` para corregir la [topología](https://wiki.openstreetmap.org/wiki/ES:Catastro_espa%C3%B1ol/Importaci%C3%B3n_de_edificios/Conversi%C3%B3n_de_datos/Programa/Especificaciones#Algoritmo_para_a.C3.B1adir_nodos_topol.C3.B3gicos_y_simplificar_nodos_duplicados),
`layer.PolygonLayer.simplify` para [simplificar](https://wiki.openstreetmap.org/wiki/ES:Catastro_espa%C3%B1ol/Importaci%C3%B3n_de_edificios/Conversi%C3%B3n_de_datos/Programa/Especificaciones#Algoritmo_para_simplificar_geometr.C3.ADas),

### ParcelLayer(BaseLayer)
La clase de parcelas catastrales es un caso específico de capa de `PolygonLayer`.

### ZoningLayer(PolygonLayer)
La clase de zonificación catastral agrega el método `set_tasks` para asignar un 
identificador único a las zonas, `export_poly` para generar un polígono que se
para hacer consultas con osmosis en lugar de Overpass. Sobreescribe `append` 
para separar geometrías multipartes lo antes posible. Es más rápido que copiar 
al SHP y hacer `BaseLayer.explode_multi_parts` después. Si no se separan las 
geometrías multiparte ocurren errores (TODO: documentar). 

### AddressLayer(BaseLayer)
La clase de direcciones define `conflate` que elimina direcciones que estén en
OSM y sin número. `get_highway_names` obtiene los nombres de las calles de los
más parecidos cercanos que encuentre en las calles de OSM.

### ConsLayer(PolygonLayer)
Clase de construcciones. 

* `explode_multi_parts` sobreescribe para filtrar de la división los edificios
  con direcciones. 
* `set_tasks` clasifica los edificios por zonas.
* `remove_outside_parts` Elimina las [partes exteriores a edificios](https://wiki.openstreetmap.org/wiki/ES:Catastro_espa%C3%B1ol/Importaci%C3%B3n_de_edificios/Conversi%C3%B3n_de_datos/Programa/Especificaciones#Partes_exteriores_a_edificios)
* `merge_building_parts` para [reducir el número de partes](https://wiki.openstreetmap.org/wiki/ES:Catastro_espa%C3%B1ol/Importaci%C3%B3n_de_edificios/Conversi%C3%B3n_de_datos/Programa/Especificaciones#Reducci.C3.B3n_del_n.C3.BAmero_de_partes) y [detectar piscinas dentro de edificios](https://wiki.openstreetmap.org/wiki/ES:Catastro_espa%C3%B1ol/Importaci%C3%B3n_de_edificios/Conversi%C3%B3n_de_datos/Programa/Especificaciones#Detecci.C3.B3n_de_piscinas_dentro_de_edificios)
* `move_address` desplaza las direcciones al contorno del edificio.
* `validate` marca edificios a corregir manualmente.
* `conflate` filtra edificios con conclicto en OSM.

## Class HighwayLayer
Clase para vías construídas con `read_from_osm` a partir de las de OSM a efectos de poder hacer consulta espacial para los nombres de las calles en las direcciones.

## cdau.py
Callejero Digital de Andalucía Unificado.

### clase Reader
Obtiene datos de direcciones para combinar usando el CSV del servicio web de la Junta

Método `conflate` combina las direcciones de CDAU y Catastro.

## download.py

Métdos:
* `wget`. Descarga una url a un archivo. Usado en `catatom.Reader.get_atom_file`, `cdau.Reader.read`, `overpass.Query.download`.

## hgwnames.py
Métodos para implementar la [conversión de nombres](https://wiki.openstreetmap.org/wiki/ES:Catastro_espa%C3%B1ol/Importaci%C3%B3n_de_edificios/Conversi%C3%B3n_de_datos/Programa/Especificaciones#Combinaci.C3.B3n_de_nombres_de_viales) de viales.

* `parse` Transforma el nombre de Catastro a las [convenciones](https://wiki.openstreetmap.org/wiki/ES:Directrices_de_etiquetado_espa%C3%B1olas#Nombrado_de_v.C3.ADas) de OSM. Usado en `layer.AddressLayer.get_highway_names`.
* `match` Selecciona el nombre más parecido entre las opciones. Si no encuentra nada parsea el nombre. Usado en `layer.AddressLayer.get_highway_names`.
* `dsmatch` Selecciona el objeto con nombre más parecido en el dataset. Usado por `catatom.Reader.get_boundary` para obtener el nombre del municipio.

## osm.py
### class Osm
Clase para un conjunto de datos de OSM. El conjunto `self.elements` sirve para almacenar elementos (nodos, vías y relaciones) sin que haya duplicados. Se puede crear instancias de elementos de un tipo determinado a través de `self.Node`, `self.Way`, etc. Usado por los métodos `to_osm` de las clases `BaseLayer` y en `CatAtom2Osm` para edificios y direcciones actuales de OSM y detectar conflictos.

### class Element
Clase base para los elementos. Si no se ha subido a la base de datos, el elemento tiene `self.id` negativo. Las etiquetas están en el diccionario `self.tags`. Las clases derivadas deben implementar el método `self.geometry()`. Se definen los métodos `self.__eq__` y `self.__hash__` para comparar los elementos al añadirlos al conjunto `self.elements`. Dos elementos se consideran iguales según sus atributos, si están en la base de datos o no y su geometría.

### clases Node, Way, Relation
Subclases de `Element`.

## osmxml.py
Métodos `serialize` para volcar datos Osm a un archivo XML y `deserialize` para obtenerlos a partir de un archivo. Usado por `CatAtom2Osm`.

## overpass.py
Interfaz con la API de Overpass

### class Query
Define una consulta, descarga y lee los resultados. Usada por `catatom.Reader.get_boundary` y `CatAtom2Osm.read_osm`.

## csvtools.py
Funciones de ayuda para convertir un diccionario en un archivo csv y viceversa. Usado por `CatAtom2Osm.get_translations` para manejar los archivos highway_types.csv y highway_names.csv y por `app` y `layer` para el archivo de asignación de etiquetas a edificios cons_labels.csv.

## qgiscompat.py
Métodos para retrocompatibilidad del código con QGIS3 y QGIS2. Obsoleto en 2.0.0

## translate.py
Métodos para traducción de los nombres empleados en Catastro a etiquetado de OSM empleados por los métodos `to_osm` de las clases `BaseLayer`.