## The wms-service-picker

### Description
A simple component for adding WMS layers to a map

The component allows a user to:
* Enter a url to a WMS service
* Be presented with a list of sublayers
* Choose sublayers to be displayed on the map and add them to the map

The component is built using the 4.x version of the ArcGIS JavaScript API.

The service used for development and for samples is https://ows.terrestris.de/osm/service. More information can be found [here](https://www.terrestris.de/en/openstreetmap-wms/) 

### Component Overview

#### Initial View

User enters the url to the service. No query parameters are included. Then they click the ***Connect*** button. An attempt is made to connect to the service to get the Capabilities

![Initial View UI](https://idt-dev.s3.amazonaws.com/View1.png)

#### Connection Status View

##### Failure to connect
If a connection could not be made or if the response is not a valid WMS payload, an error is shown

![Connection View failure UI](https://idt-dev.s3.amazonaws.com/View2_fail.png)

##### Connection success
If the connection is successful and the response is a valid WMS payload, the WMS sublayers get displayed in a list with checkboxes and a ***Add To Map*** button is displayed.

![Connection View success UI](https://idt-dev.s3.amazonaws.com/View2_success.png)

#### Add layers to map
The user selects the layers to add to the map and clicks ***Add to Map***. The layers get added to the map as an `esri/layers/WMSLayer`

### Connect to Canvas Route

The query parameters to access the canvas with a service have to be updated to enable using service that is either an Esri Image Service Layer or a WMS Service. One more parameter will be added, `type` that is either `wms` for a WMS service or `image` for an Esri Image Service. 

##### Connect to Canvas using Esri Image Service
* Using service alone - `app.html#/canvas/service?serviceUrl=<service url>&type=image` 
* Using service and subset of rasters- `app.html#/canvas/service?serviceUrl=<service url>&type=image&rasterIds=2,7`

##### Connect to Canvas using WMS Service
* Using service alone - `app.html#/canvas/service?serviceUrl=<service url>&type=wms` 
* Using service and subset of layers - `app.html#/canvas/service?serviceUrl=<service url>&type=wms&layerIds=2,7`