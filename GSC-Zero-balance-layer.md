# Zero balance layer

**Description**

The “Zero-balance” layer will be the result of a “difference” operation between the amount of potential energy estimated by the “Solar potential” service and the estimated consumption (for electricity only), with operation to be performed as a WPS interface.

The WPS will receive as input parameter the two layers to be considered (e.g. buildings) and the attributes containing the energy values to be compared.
It should be possible to manually enter estimated values for other sources of renewable energy other than solar, for instance, wind.
In some cases the layer could also be a unique one, containing both attributes (solar potential, and estimated electricity consumption).
The output will be a map to be made available as WMS and WFS layer, with predefined SLD styles.



**Work done**

Development drafted

**Work remaining**

Deployment on hub.geosmartcity.eu as Geoserver WPS service

**Current issues**

None


## Details

...