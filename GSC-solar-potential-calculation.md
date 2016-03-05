# Solar potential calculation

**Description**

The estimation of the solar potential is performed as WPS set of operation, based on the reuse of existing tools and open source libraries.

For each of the buildings considered in the calculation, the available roof surface area and the incoming solar irradiation are determined individually. The suitability of the roof surfaces will then be classified into different categories.
The user will also have the opportunity to select the typology of solar panel (from a predefined codelist) to calculate the potential energy output.
The user interface will be a web browser application, with viewing (WMS) capabilities and tightly coupled with the functionality to WPS operations.

The WPS will consider the required input parameter (DTM/DSM, 2D/3D building properties, roof type, albedo, clearness coefficient, slope, aspect, etc.) and an optional clipping area where to perform/limit the calculation.
The result of this service will be a map to be made available as WMS layer, with SLD legend/style according to the categories defined (e.g. not suitable // suitable). Therefore, each building will be classified on the basis of the “potential for renewable energy production” range, in kWh/sqm/day.



**Work done**

On development

**Work remaining**

Deployment and integrated test

**Current issues**

None


## Details

Roof type property to better analysed.