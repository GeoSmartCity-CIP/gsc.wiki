# Solar potential calculation

**Description**

The estimation of the solar potential is performed as WPS set of operation, based on the reuse of existing tools and open source libraries.

The user interface will be a web browser application, with viewing (WMS) capabilities and tightly coupled with the functionality to WPS operations.

The WPS will consider the required input parameter (DTM/DSM, 2D/3D building properties, roof type, albedo, clearness coefficient, slope, aspect, etc.) and an optional clipping area where to perform/limit the calculation.
The result of this service will be a map to be made available as WMS layer, with SLD legend/style according to the categories defined (e.g. not suitable // suitable). Therefore, each building will be classified on the basis of the “potential for renewable energy production” range, in kWh/sqm/day.

The estimation oof the solar potential is performed using the standard wps request. The request take as input the following information:

1. [Required] **dsm**: a Digital elevation model (for Portugal uses gsc:dsm_oeiras)
2. [Required] **dtm**: Digital terrain model (for Portugal uses gsc:dtm_oeiras)
3. [Required] **lin**: A single value of the Linke atmospheric turbidity coefficient
4. [Required] **alb**: A single value of the ground albedo coefficient
5. [Required] **coefbh**: A single value of the real-sky beam radiation coefficient (thick cloud)
6. [Required] **start_day**: Start day for calculate solar potential in this format dd/MM
7. [Optional] **end_day**: End day for calculate solar potential in this format dd/MM, if it isn't' suggested the end date is equal at the start date
8. [Required] **step**: Time step when computing all-day radiation sums [decimal hours]
9. [Required] **dist**: Sampling distance step coefficient (0.5-1.5)
10. [Required] **buildings**: the features representing both the “existing buildings” and the “planned buildings”, as WFS getFeature opearation
11. [Optional] **bufferArea**: Meters for buffered area. Infact the “area of interest” where to perform the estimation: this will be automatically calculated using the bounding box of the features contained in the uploaded “future” buildings dataset; the bounding box will be buffered by XXX meters, and the buffer area will be taken to clip the original DSM
12. [Optional/Required] **email**: email address for notifications when the service ends

As result of the computation a getMap request is returned with the url for the raster.

**Test case**

The simplest way to test the service can be the wps demo service that is provided by geoserver, at the following addressed: http://hub.geosmartcity.eu/geoserver/web/?wicket:bookmarkablePage=:org.geoserver.wps.web.WPSRequestBuilder and choose _**gsc:SolarPotentialCalculation**_
