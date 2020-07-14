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
If the connection is successful and the response is a valid WMS payload, the WMS sublayers get displayed in a list with checkboxes and a ***Connect to Canvas*** button is displayed.

![Connection View success UI](https://idt-dev.s3.amazonaws.com/View2_successful.png)

#### Connect to Canvas
The user selects the layers to add to the map and clicks ***Connect to Canvas***. The route is set to access the canvas with the selected sublayers

### Connect to Canvas Route

The query parameters to access the canvas with a service have to be updated to enable using service that is either an Esri Image Service Layer or a WMS Service. One more parameter will be added, `type` that is either `wms` for a WMS service or `image` for an Esri Image Service. Then for an Image Service, a `rasterIds` parameter can be added that is a comma delimited list of numbers. For WMS, a `layerNames` property can be added that is a comma delimited list of WMS sublayer names. 

##### Connect to Canvas using Esri Image Service
* Using service alone - `app.html#/canvas/service?serviceUrl=<service url>&type=image` 
* Using service and subset of rasters- `app.html#/canvas/service?serviceUrl=<service url>&type=image&rasterIds=2,7`

##### Connect to Canvas using WMS Service
* Using service alone - `app.html#/canvas/service?serviceUrl=<service url>&type=wms` 
* Using service and subset of layers - `app.html#/canvas/service?serviceUrl=<service url>&type=wms&layerNames=TOPO-WMS`

### Defining Focus Image Layer in Projects

To support WMS layers as the focus image layer in an Imagery project, the JSON schema of a project needs to be updated. Currently, the focus image layer is represented by just a url and it is assumed that the url is to an Esri Image Service. The property defining the focus image layer will change to an object that has the service url, the type of service, and the sublayers.

#### Current JSON

This JSON defines the focus image layer as an Esri Image Service with the url https://tysdev-external.dc.esri.com/arcgis/rest/services/san_fran_pan/ImageServer and with rasterIds 4 and 5.

```json
{
  "folderId": "8f7878ba3e0a4196986d9383b631a867",
  "groupId": null,
  "instructions": "asfasdf",
  "markupItemId": null,
  "measurementItemId": null,
  "rasterIds": [
    4,
    5
  ],
  "serviceUrl": "https://tysdev-external.dc.esri.com/arcgis/rest/services/san_fran_pan/ImageServer",
  "version": 2,
  "webmapId": "d0135822507947b2a3809af36f2d91e6"
}
```

#### Proposed JSON

* Same focus image layer as above. But it is defined in a property named `focusImageLayer` that has a `url` and `type` property.

  ```json
  {
    "folderId": "8f7878ba3e0a4196986d9383b631a867",
    "groupId": null,
    "instructions": "asfasdf",
    "markupItemId": null,
    "measurementItemId": null,
    "rasterIds": [
      4,
      5
    ],
    "focusImageLayer": {
      "url": "https://tysdev-external.dc.esri.com/arcgis/rest/services/san_fran_pan/ImageServer",
      "type": "image"
    },
    "version": 2,
    "webmapId": "d0135822507947b2a3809af36f2d91e6"
  }
  ```

* Use WMS service as focusImageLayer
  ```json
  {
    "folderId": "8f7878ba3e0a4196986d9383b631a867",
    "groupId": null,
    "instructions": "asfasdf",
    "markupItemId": null,
    "measurementItemId": null,
    "focusImageLayer": {
      "url": "https://ows.terrestris.de/osm/service",
      "type": "wms",
      "layerNames": ["TOPO-WMS"]
    },
    "version": 2,
    "webmapId": "d0135822507947b2a3809af36f2d91e6"
  }
  ```