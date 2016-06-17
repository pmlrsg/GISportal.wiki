The example file is at [config_examples/vectorLayers.json](https://github.com/pmlrsg/GISportal/blob/master/config_examples/vectorLayers.json)

It goes in the domain folder: `config/site_settings/<domain>/vectorLayers.json`

This file is an array of objects. Each object in the array represents a single WFS server.

Each object must contain a `"services"` block which contains a `"wfs"` block. Inside the `"wfs"` block you must specify a `"url"`. The URL is a path to a WFS endpoint and can be run through an inbuilt proxy (if needed) by encoding the URL and pre-pending the string: `"/app/settings/proxy?url="`.
Alongside `"url"`, you need a `"vectors"` Array. `"vectors"` is an Array of objects, each object being a single data set.

| Variable          | Description                                                                                           |
|-------------------|-------------------------------------------------------------------------------------------------------|
| name              | The name to be displayed to the user                                                                  |
| id                | The id of the layer on the server. Will be used as a unique identifier in the portal                  |
| variableName      | The variable name, as supplied by the WFS service                                                     |
| abstract          | Description of the layer                                                                              |
| desc              | Description (similar to abstract)                                                                     |
| provider          | The provider of the data                                                                              |
| maxFeatures       | The maximum number of features to be requested in each request. Can be an integer or the string "ALL" |
| vectorType        | The type of the vector. "POLYGON", "POINT" or "LINE" (used for styling)                               |
| tags              | An object of tags with the key being the tag name and the value being the corresponding value         |
| boundingBox       | The bounding box (extent) of the vector. Look at the example for formatting.                          |
| exBoundingBox     | The bounding box (extent) of the vector. Look at the example for formatting.                          |
| ignoredParameters | An Array of vector parameters to be hidden from the user                                              |
| defaultProperty   | The default property used for styling                                                                 |
| defaultProperties | Array of all propertied available for use when styling                                                |