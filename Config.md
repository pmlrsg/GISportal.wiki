Both `config.js` & `server-config.js` files go inside the domain specific folder for each portal you are running on an instance.
`global-server-config.js` goes just inside the `config` folder


## config.js

The example file is at [config_examples/config.js](https://github.com/pmlrsg/GISportal/blob/master/config_examples/config.js)

It goes in the domain folder: `config/site_settings/<domain>/config.js`

| Variable                      | Description                                                                                                                                                                                         | Possible Values                                                    | Default      |
|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|--------------|
| aboutPage                     | The Page you would like the user to be taken to when they click 'About'.                                                                                                                            | URL                                                                | '/'          |
| aboutText                     | The Text you would like the user to see on the 'About' button.                                                                                                                                      | String                                                             | 'About'      |
| aboveMaxColor                 | What the ABOVEMAXCOLOR should default to.                                                                                                                                                           | 'black', 'white', or 'transparent'                                 | 'black'      |
| analytics                     | See [analytics page](Analytics).                                                                                                                                                                                 | Object                                                             |              |
| autoResumeSavedState          | Should any Saved state be loaded automatically?                                                                                                                                                     | boolean                                                            | false        |
| autoScale                     | Should layers auto scale by default.                                                                                                                                                                | boolean                                                            |              |
| bingMapsAPIKey                 | A Bing maps API Key.                                                                                                                                                           | String                                                             |              |
| belowMincolor                 | What the BELOWMINCOLOR should default to.                                                                                                                                                           | 'black', 'white', or 'transparent'                                 | 'black'      |
| browseMode                    | tabs = original method of 3 tabs; selectlist = makes all available categories selectable from a drop down list; simplelist = a simple list of all the ids in the portal.                            | 'tabs', 'selectlist' or 'simplelist'                               | 'selectlist' |
| browserRestriction | Deny access to older browsers;  advisory=Tell them only, strict=Stop them, undefined=Allow.                                                                                                         | 'advisory' or 'strict'                                             |              |
| cacheTimeout                  | Time in minutes that have to pass before a user can refresh the cashed config file                                                                                                                  | Int                                                                | 60           |
| catDisplayNames               | Used to give a nice format to a tag category. Overwrites the case of text. The key is the display name and the value is the nice format that you would like it to have                       | Object                                                             |              |
| categoryPriorities            | This is a prioritised list of tags so they are shown at the top of the selectlist                                                                                                                   | Array of Strings                                                   |              |
| collaborationFeatures         | See [collaboration page](Collaboration).                                                                                                                                                                             | Object                                                             |              |
| colorbands                    | How many colourbands should scalebars have?                                                                                                                                                         | 1-255                                                              | 255          |
| countryBorder                 | Object containing 'defaultLayer': ("countries_all_white", "countries_all_black" or "countries_all_blue") and 'alwaysVisible': (true or false),> If true the defaultLayer will be visible at page load. |                                                                    |              |
| defaultBaseMap                | The base map that you would like to see when the page loads                                                                                                                                         | 'EOX', 'GEBCO', 'MetacartaBasic', 'Landsat', 'BlueMarble' or 'OSM' | 'EOX'        |
| defaultCategory               | Used to give the default category to show on load (must be an existing category).                                                                                                                   | String                                                             |              |
| defaultLog                    | Should layers log (scale) by default.                                                                                                                                                               | boolean                                                            |              |
| defaultStyle                  | The style that you would like layers to try to load in first.                                                                                                                                       | String                                                             |              |
| hiddenCategories              | A list of categories to be hidden.                                                                                                                                                                  | Array of Strings                                                   |              |
| logoImage                     | A URL to an image to use for the logo.                                                                                                                                                               | String                                                             |              |
| markdownPriorities            | This is a prioritised list of tags so they are shown in the right order in the markdown                                                                                                             | Array of Strings                                                   |              |
| pageTitle                     | The Page title to be shown in the browser.                                                                                                                                                          | String                                                             | 'GIS Portal' |
| requiresTermsAndConditions    | Do we require terms and conditions agreement to use the portal                                                                                                                                      | boolean                                                            |              |
| showGraticules                | Should links be shown to the tutorial walkthroughs?                                                                                                                                                    | boolean                                                            |              |
| showTutorialLinks             | Should we display latitude and longitude lines on the map?                                                                                                                                          | boolean                                                            |              |
| siteMode                      | Is this a production or dev site                                                                                                                                                                    | 'development' or 'production'                                      | 'production' |
| skipWelcomePage               | Always skip the welcome page, also skips T&C                                                                                                                                                        | boolean                                                            |              |
| splashImage                   | The image that you would like to be displayed on the splash page                                                                                                                                    | URL                                                                |              |
| startPageHTML                 | The HTML that you would like to be displayed on the splash welcome page.                                                                                                                            | HTML                                                               |              |

Once these settings have been changed, they will be applied when any user (re)loads the portal. There is no need to restart node or anything.


## global-config-server.js


The example file is at [config_examples/global-config-server.js](https://github.com/pmlrsg/GISportal/blob/master/config_examples/global-config-server.js)

It goes in the base of the config path `config/global-config-server.js`

| Variable | Description                                                                                                                                                              | Possible Values |
|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|
| appPort  | The port that the node application will run on                                                                                                                           | Int             |
| redisURL | The URL of the redis database to be used                                                                                                                                 | URL             |
| session  | An Object containing 'secret' (any secret string) and an 'age'  (The max age of a session).<br/>If age is set to 0, the session will be killed when the user closes a window | Object          |

Once these settings have been changed, node will need to be restarted to apply these changes.

## config-server.js

The example file is at [config_examples/config-server-template.js](https://github.com/pmlrsg/GISportal/blob/master/config_examples/config-server-template.js):

It goes in the domain folder: `config/site_settings/<domain>/config-server-template.js`

| Variable | Description                                                                                                                           | Possible Values  |
|----------|---------------------------------------------------------------------------------------------------------------------------------------|------------------|
| admins   | A list of emails of users that you would like to have admin privileges on this portal                                                 | Array of Strings |
| tokens | An object containing the authorised API tokens and email that they're linked to. An optional guest token where 'guest' is used instead of an email will enable guest access to the api. | Object |
| logDir | The directory to store request logs for this domain. | String |
| plottingDownloadDir | The directory to download netCDF files to for plotting. | String |
| auth     | The google authentication settings for this portal (See [installation](install_script#auth)) | Object           |
| cssFile  | The CSS file that you would like the portal to use. Options are in `html/css` (do not include '.css' or '.css.map' extension)           | String           |

Once these settings have been changed, node will need to be restarted to apply these changes.