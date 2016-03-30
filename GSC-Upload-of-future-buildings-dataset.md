# Upload of future buildings dataset

**Description**
Ingestion of small datasets representing spatial features of new/designed future buildings where to perform solar potential analysis.
The ingestion is a simple on-the-fly upload of small-sized files in the following formats:
* SHP (optionally, with Z dimension)
* GML (optionally, with Z dimension)
* KML
* CityGML

Data are automatically ingested into a spatial database (PostGIS) and temporarily appended to existing tables already containing spatial features of existing buildings.


**Work done**

Definition of db structure to store data of files SHP, KML, GML and CityGML.

Implemented processing and ingestion of files: shp, kml and gml. Every possibilities are already provided thru one single REST service.
It was implemented automatic managing of dataset with different epsg. A new pilot can ulpload data in own reference system without any preconfiguration 

**Work remaining**

Validation of input data

**Current issues**


## Details

To define supported versions of the input file