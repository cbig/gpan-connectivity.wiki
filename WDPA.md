## Importing the data (2015-06-15)

1. Data (`WDPA_June2015-shapefile.zip`) downloaded from http://www.protectedplanet.net/ on 2015-06-26. Zip-file contains two shapefiles:  
  1. `WDPA_June2015-shapefile-points.shp`
  2. `WDPA_June2015-shapefile-polygons.shp`
2. Both shapefiles imported into `gis` database on arnold using shp2pqsql-gui. **NOTE** Using geography-type in  the geometry field.
3. CLUSTER the database:
```
su - postgres
psql -d gis -U gisuser
CLUSTER wdpa.wdpa_poly USING wdpa_poly_geog_idx;
```