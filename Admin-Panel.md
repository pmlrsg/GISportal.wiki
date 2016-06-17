The administration panel is available to all logged in users, it gives them the ability to configure their own layers, and (if they have administration privileges) all layers in the portal.

To go to the admin panel you must go to the `Display settings` tab on the left panel, and click `Configure Internal Layers`.

You will see a list of servers that you have the ability to edit. Using the button on the left, you can see which layers the server includes. The tools on the right allow you to `refresh`, `edit`, and `delete` each server.

### Refresh
This will reload information from the server. Useful if you have a frequently changing data.

### Delete
This will remove the server from the protal.

### Edit
This allows you to edit all of the information for each layer. There is a section at the top that holds information about the server. This data will be added to all of the layers on the server.
The section at the bottom has information about each individual indicator, below is an overview of the variables

| Variable                                    | Description                                                                                                                                         |
|---------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| Do Not Include This Layer                   | A checkbox to specify layers that you would like to be hidden (at least one indicator must be visible per server)                                   |
| Display Name                                | The name that you would like the users to see for each indicator. (Added to tags as 'niceName' as well)                                             |
| Abstract                                    | A little bit of information about an indicator.                                                                                                     |
| ScalePoints (if available)                  | Allows you to add scale points to a layer's scalebar                                                                                                |
| Scalebar Custom URL                         | A URL to use for the scalebar instead of the default for that layer                                                                                 |
| Color Bar Only                              | Allows you to request only the color bar from the data server                                                                                       |
| Height                                      | The height of the scalebar                                                                                                                          |
| Width                                       | The width of the scalebar                                                                                                                           |
| Logarithmic (if available)                  | Should the layer be loaded with a logarithmic scale                                                                                                 |
| Min & Max (if available)                    | The minimum and maximum values to be sent to the server with the request for the scalebar                                                           |
| Colour Bands (if available)                 | The number of colour bands to show on the scalebar                                                                                                  |
| Below Min & Above Max Colour (if available) | The colour that you would like to be displayed for data outside of the bounds of the minimum and maximum values                                     |
| Auto Scale (if available)                   | Should the layer automatically scale when it is loaded. can also be set to use the portal default                                                   |
| Default Style (if available)                | What style should the layer load with                                                                                                               |
| Left and Right rotation                     | This allows you to rotate the scalebar (Note that this also means that the width and height may become reversed as the rotation is done afterwards) |
| Tags                                        | See [below](#tags) for information                                                                                                                           |

### Tags

There is a set of tags that are standard, they do not have to have a value, but they will always be shown on the form.
All tags are comma separated values, this allows you to specify multiple tags for each tag name.
To add a tag, all you need to do it click on the `Add Another Tag` button under the list of tags, and specify a name

### Add To All
When you are on the first indicator of a server you will have the option to copy some values to all of the other layers. The `Add To All` next to tags allows you to copy the value of the box to all of the indicators of the server. This is also the case for the `Copy To All` next to the `Do Not Include This Layer` checkbox and the `Add To All` buttons next to some of the scalebar parameters. The only exception is the `Add Scalebar Information To All` button, which adds some predefined values to all of the layers (handy for any THREDDS users).