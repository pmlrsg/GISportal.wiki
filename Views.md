Views allow you to specify some variables to load predefined layers and map areas when a user clicks on them.

View files go into the views folder in the domain folder: `config/site_settings/<domain>/views/<view_name>.json`

The example file is at [config_examples/view.json](https://github.com/pmlrsg/GISportal/blob/master/config_examples/view.json)

| Variable        | Description                                                                                                                              | Example                       |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| baseMap         | Would you like to display a different base map?                                                                                          | 'OSM'                         |
| borders         | Would you like to display different border lines? (0 if none)                                                                            | 'countries_all_black'         |
| bounds          | The bounds of the area you would like the view to zoom to (Must be in degrees)                                                           | [-10.723,49.219,2.637,62.402] |
| date         | The date you would like the view to load                                                                          | '2009-11-22'         |
| graticules      | Would you like to display lat/lon graticules?                                                                                            | true or false                 |
| layerListFilter | This refines the layers you want to list                                                                                                 | See [below](#how-to-filter-layerlistfilter--layerloadfilter) for explaination    |
| layerLoadFilter | This refines the layers you want to load (Know that if you have a list filter the load filter will have to match layers in the filtered) | See [below](#how-to-filter-layerlistfilter--layerloadfilter) for explaination    |
| noPan           | Set to true if you would like to prevent the user from dragging the map                                                                  | true                          |
| projection      | Would you like to display a different projection? (Will only be displayed if compatible with the basemap                                 | 'EPSG:3857'                   |
| title           | The title of the view for the user to see                                                                                                | 'Example View'                |

## How To Filter (layerListFilter & layerLoadFilter)

To filter both the layers you would like to list and load, you must set the relevant variables to a list of objects that replicate the `gisportal.layers` object.

Here are some examples:

    "layerListFilter": [
        {
            "tags":{
                "data_provider":"CEH",
                "interval":"Daily"
            }
        },
        {
            "tags":{
                "data_provider":"CNRS"
            }
        }
    ]

The above example would list any layers that are Daily CEH layers OR any CNRS layers

    "layerLoadFilter": [
        {
            "tags":{
                "data_provider":"CEH",
                "interval":"Daily"
            },
            "urlName":"SWnet"
        },
        {
            "tags":{
                "data_provider":"CNRS",
                "interval":"Daily"
            },
            "urlName":"SWnet"
        }
    ]

The above example would load any layers that are Daily CEH with the urlName of SWnet layers AND any Daily CNRS layers with the urlName of SWnet