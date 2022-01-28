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


[Más pruebas](https://github.com/OSM-es/CatAtom2Osm/blob/master/test/benchmark.py)
