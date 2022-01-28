# Pruebas de velocidad de distintas consultas sobre una capa GML.

## Consulta no espacial usando QgsFeatureRequest

    def test_query1(self):
        layer = BaseLayer('test/tfbu.gml', 'building', 'ogr')
        t = time.time()
        exp = QgsExpression("regexp_match(localId, '^58900')")
        request = QgsFeatureRequest(exp)
        n = 0
        for feat in layer.getFeatures(request):
            n += 1
        print("Test1", 1000*(time.time() - t), n)

## Consulta no espacial con recorrido secuencial

    def test_query2(self):
        layer = BaseLayer('test/tfbu.gml', 'building', 'ogr')
        t = time.time()
        n = 0
        for feat in layer.getFeatures():
            if feat['localId'][0:5] == '58900':
                n += 1
        print("Test2", 1000*(time.time() - t), n)

## Consulta espacial con índices

    def test_query3(self):
        layer = BaseLayer('test/tfbu.gml', 'building', 'ogr')
        t = time.time()
        n = 0
        index = layer.get_index()
        features = {f.id(): f for f in layer.getFeatures()}
        fids = []
        for fid in index.intersects(zone.boundingBox()):
            geom = features[fid].geometry()
            if zone.contains(geom) or zone.overlaps(geom):
                n += 1
        print("Test3", 1000*(time.time() - t), n)

## Consulta espacial con recorrido secuencial

    def test_query4(self):
        layer = BaseLayer('test/tfbu.gml', 'building', 'ogr')
        t = time.time()
        n = 0
        for feat in layer.getFeatures():
            geom = feat.geometry()
            if zone.contains(geom) or zone.overlaps(geom):
                n += 1
        print("Test4", 1000*(time.time() - t), n)

## Resultados

    Test1 2495.121955871582  4
    Test2 2487.3838424682617  4
    Test3 4912.240028381348  4
    Test4 2653.1059741973877  4
    ----------------------------------------------------------------------
    Ran 4 tests in 13.593s

    Test1 2389.88995552063  4
    Test2 2496.5009689331055  4
    Test3 4824.962139129639  4
    Test4 2630.002021789551  4
    ----------------------------------------------------------------------
    Ran 4 tests in 12.807s

    Test1 2387.5579833984375  4
    Test2 2489.0189170837402  4
    Test3 5980.453014373779  4
    Test4 3341.521978378296  4
    ----------------------------------------------------------------------
    Ran 4 tests in 14.746s

    Test1 2615.1859760284424  4
    Test2 2579.908847808838  4
    Test3 5037.821054458618  4
    Test4 2752.7740001678467  4
    ----------------------------------------------------------------------
    Ran 4 tests in 13.463s

    Test1 2446.110963821411  4
    Test2 2527.9951095581055  4
    Test3 4787.223100662231  4
    Test4 2680.2451610565186  4
    ----------------------------------------------------------------------
    Ran 4 tests in 12.912s

## Conclusiones

El método 1 y 2 dan resultados similares. En las consultas espaciales, el método 3 es casi instantáneo si no se contabiliza el tiempo que tardan en construirse los índices. Si se pueden reaprovechar para varias consultas merece la pena. En el caso de una única consulta es más rápido el recorrido secuencial.

Falta comprobar la variación según el número de datos.

# Pruebas de acceso a características por id vs bucle

        it = 1
        building_gml = self.cat.read("building")
        m = building_gml.featureCount()
        print(f'contiene {m} features')
        t = timeit(lambda: building_gml.getFeature(int(m / 4)), number=it)
        print(f'getFeature {int(m / 4)} (25%): {t:0.3}')
        t = timeit(lambda: building_gml.getFeature(int(m / 2)), number=it)
        print(f'getFeature {int(m / 2)} (50%): {t:0.3}')
        t = timeit(lambda: building_gml.getFeature(m - 1), number=it)
        print(f'getFeature {m - 1} (100%): {t:0.3}')

        def fn1(n):
            for f in building_gml.getFeatures():
                if f.id() == n:
                    return f
        t = timeit(lambda: fn1(int(m / 4)), number=it)
        print(f'bucle getFeatures 25%: {t:0.3}')
        t = timeit(lambda: fn1(int(m / 2)), number=it)
        print(f'bucle getFeatures 50:% {t:0.3}')
        t = timeit(lambda: fn1(m - 1), number=it)
        print(f'bucle getFeatures 100%: {t:0.3}')
        f50 = fn1(int(m / 2))
        bb = f50.geometry().boundingBox().buffered(500)
        t = timeit(lambda: building_gml.selectByRect(bb), number=it)
        print(f'selectByRect (bounding box radio 500): {t:0.3}')
        print(f'selección {building_gml.selectedFeatureCount()} features')

        def fn2():
            building_gml.selectByRect(bb)
            fids = building_gml.selectedFeatureIds()
            n = 0
            for f in building_gml.getFeatures():
                if f.id() in fids:
                    n += 1
        t = timeit(lambda: fn2(), number=it)
        print(f'selectByRect + selectedFeatureIds + bucle getFeatures: {t:0.3}')

        def fn3(bb):
            for f in building_gml.getFeatures():
                if bb.contains(f.geometry().boundingBox()):
                    pass
        t = timeit(lambda: fn3(bb), number=it)
        print(f'bucle + contains: {t:0.3}')

        # esto es eterno (25x más lento)
        # building_gml.selectByRect(bb)
        # for f in building_gml.getSelectedFeatures():
        #     pass

Resultados:

    catastro@0cb5d9868f94:~$ catatom2osm 28900
    2022-01-28 07:35:53,321 - INFO - Leídos 124183 características en '28900/A.ES.SDGC.BU.28900.building.gml'
    contiene 124183 features
    getFeature 31045 (25%): 10.1
    getFeature 62091 (50%): 4.15
    getFeature 124182 (100%): 8.26
    bucle getFeatures 25%: 2.35
    bucle getFeatures 50:% 4.7
    bucle getFeatures 100%: 9.34
    selectByRect (bounding box radio 500): 8.0
    selección 1059 features
    selectByRect + selectedFeatureIds + bucle getFeatures: 18.7
    bucle + contains: 9.54
    catastro@0cb5d9868f94:~$ catatom2osm 28900
    2022-01-28 07:37:24,191 - INFO - Leídos 124183 características en '28900/A.ES.SDGC.BU.28900.building.gml'
    contiene 124183 features
    getFeature 31045 (25%): 10.0
    getFeature 62091 (50%): 4.13
    getFeature 124182 (100%): 8.25
    bucle getFeatures 25%: 2.33
    bucle getFeatures 50:% 4.64
    bucle getFeatures 100%: 9.23
    selectByRect (bounding box radio 500): 7.96
    selección 1059 features
    selectByRect + selectedFeatureIds + bucle getFeatures: 18.7
    bucle + contains: 9.88
    catastro@0cb5d9868f94:~$ catatom2osm 28900
    2022-01-28 07:40:50,601 - INFO - Leídos 124183 características en '28900/A.ES.SDGC.BU.28900.building.gml'
    contiene 124183 features
    getFeature 31045 (25%): 10.1
    getFeature 62091 (50%): 4.2
    getFeature 124182 (100%): 8.28
    bucle getFeatures 25%: 2.35
    bucle getFeatures 50:% 4.64
    bucle getFeatures 100%: 9.27
    selectByRect (bounding box radio 500): 7.96
    selección 1059 features
    selectByRect + selectedFeatureIds + bucle getFeatures: 18.5
    bucle + contains: 9.47

    catastro@0cb5d9868f94:~$ catatom2osm 38900 (it = 10)
    2022-01-28 07:44:39,339 - INFO - Leídos 23641 características en '38900/A.ES.SDGC.BU.38900.building.gml'
    contiene 23641 features
    getFeature 5910 (25%): 4.98
    getFeature 11820 (50%): 7.21
    getFeature 23640 (100%): 14.6
    bucle getFeatures 25%: 4.05
    bucle getFeatures 50:% 8.19
    bucle getFeatures 100%: 16.5
    selectByRect (bounding box radio 500): 14.2
    selección 1600 features
    selectByRect + selectedFeatureIds + bucle getFeatures: 34.6
    bucle + contains: 17.1

# Pruebas de formatos

        it = 1
        (__, gml_path, zip_path, __) = self.cat.get_layer_paths('building')
        n = f'/vsizip/{zip_path}/{os.path.basename(gml_path)}'
        building_gml = layer.BaseLayer(n, 'building')
        m = building_gml.featureCount()
        print(f'contiene {m} features')
        n = self.cat.get_path('building.shp')
        t = timeit(lambda: building_gml.export(n), number=1)
        print(f'exporta a shp: {t:0.3}')
        t = timeit(lambda: layer.BaseLayer(n, 'building'), number=1)
        print(f'lee shp: {t:0.3}')
        building_shp = layer.BaseLayer(n, 'building')
        n = self.cat.get_path('building.gpkg')
        t = timeit(lambda: building_gml.export(n, 'GPKG'), number=1)
        print(f'exporta a geopackage: {t:0.3}')
        t = timeit(lambda: layer.BaseLayer(n, 'building'), number=1)
        print(f'lee gopackage: {t:0.3}')
        building_gpk = layer.BaseLayer(n, 'building')
        building_mem = layer.BaseLayer('MultiPolygon', 'building', 'memory')
        t = timeit(lambda: building_mem.append(building_gml), number=1)
        print(f'append a memoria: {t:0.3}')
        def fn(l):
            for f in l.getFeatures():
                pass
        t = timeit(lambda: fn(building_gml), number=it)
        print(f'bucle gml: {t:0.3}')
        t = timeit(lambda: fn(building_shp), number=it)
        print(f'bucle shp: {t:0.3}')
        t = timeit(lambda: fn(building_gpk), number=it)
        print(f'bucle geopackage: {t:0.3}')
        t = timeit(lambda: fn(building_mem), number=it)
        print(f'bucle in memory: {t:0.3}')

Resultados

    catastro@0cb5d9868f94:~$ catatom2osm 28900
    contiene 124183 features
    Warning 1: Field gml_id of width 255 truncated to 254.
    Warning 6: Normalized/laundered field name: 'beginLifespanVersion' to 'beginLifes'
    ...
    exporta a shp: 21.8
    lee shp: 0.0119
    Warning 1: A geometry of type MULTIPOLYGON is inserted into layer building of geometry type POLYGON, which is not normally allowed by the GeoPackage specification, but the driver will however do it. To create a conformant GeoPackage, if using ogr2ogr, the -nlt option can be used to override the layer geometry type. This warning will no longer be emitted for this combination of layer and feature geometry type.
    exporta a geopackage: 13.3
    lee gopackage: 0.4
    append a memoria: 29.3                                                                                                                           
    bucle gml: 9.21
    bucle shp: 1.48
    bucle geopackage: 1.28
    bucle in memory: 0.0878

Con el zip desinflado a gml

    catastro@b7ceddc611b3:~/test$ catatom2osm 28900
    contiene 124183 features
    lee shp: 0.0116
    exporta a geopackage: 12.7
    lee gopackage: 0.391
    append a memoria: 28.4
    bucle gml: 8.66
    bucle shp: 1.45
    bucle geopackage: 1.27
    bucle in memory: 0.0956


[Más pruebas](https://github.com/OSM-es/CatAtom2Osm/blob/master/test/benchmark.py)
