# Estimation of energy performance of buildings

## Description 
The model estimate energy need (in kWh/m2*year) of residential buildings  based on physical/thermal properties like age of construction, hegth, building type,.... and thermal propierties based on TABULA project. 

The estimation of the energy neeeded at building level will be performed using the standard wps request. The request take as input the following information.
* **layer**: contain the FeatureCollection of the buildings layer 
* **climaticZone**: it contains the codename of the tabula climatc zone defined by tabula that is used to compute the energy performace of buildings
* **begin**: name of the attribute that contains the beging construction year of buildings (not mandatory)
* **end**: name of the attribute that contains the end construction year of buildings (mandatory). If the begin filed is use the data consodered by the computation i the midle of the 2 values.
* **height**:name of the attribute that contains the heigtht of the building.
* **floors**:name of the attribute that contains the number of floors of the building.
* **aveFloor**:name of the attribute that contains the information of the average floor heigth of the building.
* **refurbihment**:  name of the attribute that contains the information about the refurbihment level. The values on the layer can be: 
 * 0 : no refurbihment
 * 1 : standard
 * 2 : advance
If this field is not edited all building use the standard refurbihment
* **residential**:  name of the attribute that indicates whether the building is residential. 
If this field is not edited all building is considered as residential 
* **id**: field that indicate a key to add at the layer that will be generate. 

As result of the computation a FeatureCollection is returned. it contatis the following main properies:
* **epe** : 
* **epi** : 
* **epht** : 
* **uRoof** : 
* **uFloor** : 
* **uWall** : 
* **uWind** : 
* **deltaUbridge** : 


## How use the service






## Test case
A simpler way to test the service can be the wps demo service that is provided by geoserver, at the following addressed:
http://hub.geosmartcity.eu/geoserver/web/?wicket:bookmarkablePage=:org.geoserver.wps.web.WPSRequestBuilder. 

Simple layer is stored on the geoserver: "test:ferrra_centro" and can be used as map  layer. The climatic zone that is refered by the layer is "it_mid". Other information are : 
* begin = begin 
* end = end 
* height = height_val
* floors  = floors
* aveFloor  = ave_floor
* refurbihment = refurbishm
* residential = residential
* id = gid


