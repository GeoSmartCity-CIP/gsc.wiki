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

Partially implemented processing and ingestion of files: shp, kml and gml. Every possibilities are already provided thru one single REST service. 

**Work remaining**

Processing and ingestion of CityGml files.

Finalization of the writing of kml geometry in db


**Current issues**

3d geometry processing in shape format


## Details

To define supported versions of the input file