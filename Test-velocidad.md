    def test_query1(self):
        layer = BaseLayer('test/tfbu.gml', 'building', 'ogr')
        t = time.time()
        exp = QgsExpression("regexp_match(localId, '^58900')")
        request = QgsFeatureRequest(exp)
        n = 0
        for feat in layer.getFeatures(request):
            n += 1
        print("Test1", 1000*(time.time() - t), n)

    def test_query2(self):
        layer = BaseLayer('test/tfbu.gml', 'building', 'ogr')
        t = time.time()
        n = 0
        index = layer.get_index()
        #features = {f.id(): f for f in layer.getFeatures()}
        fids = []
        for fid in index.intersects(zone.boundingBox()):
            geom = layer.getFeature(fid).geometry() # features[fid].geometry()
            if zone.contains(geom) or zone.overlaps(geom):
                n += 1
        print("Test2", 1000*(time.time() - t), n)

    def test_query3(self):
        layer = BaseLayer('test/tfbu.gml', 'building', 'ogr')
        t = time.time()
        n = 0
        for feat in layer.getFeatures():
            if feat['localId'][0:5] == '58900':
                n += 1
        print("Test3", 1000*(time.time() - t), n)

    def test_query4(self):
        layer = BaseLayer('test/tfbu.gml', 'building', 'ogr')
        t = time.time()
        n = 0
        for feat in layer.getFeatures():
            geom = feat.geometry()
            if zone.contains(geom) or zone.overlaps(geom):
                n += 1
        print("Test4", 1000*(time.time() - t), n)


