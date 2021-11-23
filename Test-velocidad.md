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

[Más pruebas](https://github.com/OSM-es/CatAtom2Osm/blob/master/test/benchmark.py)