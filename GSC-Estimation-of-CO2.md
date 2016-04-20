# Estimation of CO2 equivalent emission

**Description**

Similarly to the estimation of the energy performance, the calculation of the CO2 emissions will be based on an algorithm using in input spatial feature (buildings) with attributes either containing the value of the estimated energy performance.


**Work done**

Technical analysis and development as WPS operation (Geoserver) with calculation at database level (PostreSQL/PostGIS)

**Work remaining**

Deployment on hub.geosmartcity.eu as GeoServer WPS

**Current issues**

None


## Details
The goal of this service is the estimation of equivalent tons of CO2 emissions for buildings , based on the energy performance.
Similarly to the estimation of the energy performance, the calculation of the CO2 emissions will be based on an algorithm that using as input spatial feature (buildings) with attributes like energy performance. The service is provided using the WPS standard. The implementation is based on the geoserver WPS extensions