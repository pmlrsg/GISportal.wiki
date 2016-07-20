There are a few different URL parameters that can be defined to load the portal in the way that you would like, here is how they work:

| Parameter     | Description                                                                                                                                                   |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| refresh_cache | Used with `wms_url` to specify whether or not to refresh the server cache file.                                                                               |
| room          | This is the ID of a collaboration room. Given to you when you click the `invite people` button, and sent to any emails you give before starting collaboration |
| state         | The ID of a state (Given when you click share).                                                                                                               |
| url_name      | The URL Name for a variable you would like to load. If used in conjunction `wms_url` it will load the specific layer.                                         |
| view          | The name of a view that you would like to load.                                                                                                               |
| wms_url       | This can be defined to load data from a WMS URL.                                                                                                              |
| date    | The date to be selected from temporal range |

Here are some examples:

## wms_url, url_name and refresh_cache
https://portal.marineopec.eu/?wms_url=https%3A%2F%2Frsg.pml.ac.uk%2Fthredds%2Fwms%2FCEFAS_GEN_HC&url_name=Cod__adult_&refresh_cache=true

loads the marineopec portal. The portal would load the WMS URL `https://rsg.pml.ac.uk/thredds/wms/CEFAS_GEN_HC` and load the layer with the url name `Cod__adult_`. The cache will also be refreshed to make sure the data is up to date.


## View
http://visual.pml.ac.uk/?view=overview

loads the demonstration portal. The portal will then load the `overview` view