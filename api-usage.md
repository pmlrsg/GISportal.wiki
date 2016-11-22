# API Version 1

## Request URL general format
`https://portal-domain/api/<version>/<token>/<command>`

### Python example prerequisite
```python
import json
import requests
api_url = 'https://domain/api/1/token/'
```
If the server requires basic authentication:
```python
auth = ('username', 'password')
```
Also add `auth=auth` as an extra parameter on `requests.get` or `requests.post` in examples.

## Get Cache
### Get all cache files in full
---
#### GET command
`/get_cache`

#### Response
##### 200
Array of JSON objects from cache files.  
If there are no cache files (that you have access to) then the array will be empty.

#### Description
This will return all the cache files that you have access  to in full. If you are a normal user, this will be your cache files and global cache files. If you are an admin, this will be every cache file on the server.

#### Example
##### Code
```python
r = requests.get(api_url + 'get_cache')
cache = json.loads(r.text)
```
##### Response
```json
[
   {
      "wmsURL": "https://rsg.pml.ac.uk/thredds/wms/CCI_ALL-v3.0-DAILY?", 
      "timeStamp": "2016-10-26T09:10:41.687Z", 
      "serverName": "rsg.pml.ac.uk-thredds-wms-CCI_ALL-v3.0-DAILY", 
      "server": {
         "Layers": [
            {
               "colorbands": 255, 
               "autoScale": "default", 
               "Name": "adg_412_bias", 
               "tags": {
                  "indicator_type": [
                     "PML RSG THREDDS Data Server"
                  ], 
                  "data_provider": "Plymouth Marine Laboratory", 
                  "niceName": "Bias of Absorption Coefficient for Dissolved and Detrital Material at 412 Nm."
               }, 
               "Abstract": "Bias of absorption coefficient for dissolved and detrital material at 412 nm.", 
               "Title": "Bias of Absorption Coefficient for Dissolved and Detrital Material at 412 Nm.", 
               "LastDate": "2015-12-31", 
               "FirstDate": "1997-09-04", 
               "LegendSettings": {
                  "Rotation": 90, 
                  "scalePoints": true, 
                  "Parameters": {
                     "width": 30, 
                     "colorbaronly": true, 
                     "height": 500
                  }
               }, 
               "include": true, 
               "EX_GeographicBoundingBox": {
                  "WestBoundLongitude": "-179.9791717529297", 
                  "NorthBoundLatitude": "89.97916412353516", 
                  "EastBoundLongitude": "179.9791717529297", 
                  "SouthBoundLatitude": "-89.97916412353516"
               }
            }, 
            ...
         ]
      }, 
      "provider": "Plymouth Marine Laboratory", 
      "owner": "pmpc1310.npm.ac.uk", 
      "wcsURL": "https://rsg.pml.ac.uk/thredds/wcs/CCI_ALL-v3.0-DAILY", 
      "contactInfo": {
         "person": "Remote Sensing Group", 
         "position": "", 
         "email": "rsgweb@pml.ac.uk", 
         "phone": "", 
         "address": ""
      }, 
      "options": {
         "providerShortTag": "Plymouth_Marine_Laboratory"
      }
   }, 
...
]
```

### Get cache servers
---
#### GET command
`/get_cache_servers`

#### Response
##### 200
Array of server JSON objects.  
If there are no cache files (that you have access to) then the array will be empty.

#### Description
This will return just the main server details from the cache files you have access to instead of the full files.

#### Example
##### Code
```python
r = requests.get(api_url + 'get_cache_servers')
cache = json.loads(r.text)
```
##### Response
```json
[
   {
      "wmsURL": "https://rsg.pml.ac.uk/thredds/wms/CCI_ALL-v3.0-DAILY?", 
      "timeStamp": "2016-10-26T09:10:41.687Z", 
      "serverName": "rsg.pml.ac.uk-thredds-wms-CCI_ALL-v3.0-DAILY", 
      "provider": "Plymouth Marine Laboratory", 
      "owner": "pmpc1310.npm.ac.uk", 
      "contactInfo": {
         "person": "Remote Sensing Group", 
         "position": "", 
         "email": "rsgweb@pml.ac.uk", 
         "phone": "", 
         "address": ""
      }
   },
...
]
```

### Get cache layers
---
#### GET command
`/get_cache_layers`

#### Response
##### 200
Array of server JSON objects that include an array of layers.  
If there are no cache files (that you have access to) then the array will be empty.

#### Description
This will return the main server details including a summary of their layers from the cache files you have access to.

#### Example
##### Code
```python
r = requests.get(api_url + 'get_cache_layers')
cache = json.loads(r.text)
```
##### Response
```json
[
   {
      "wmsURL": "https://rsg.pml.ac.uk/thredds/wms/CCI_ALL-v3.0-DAILY?", 
      "timeStamp": "2016-10-26T09:10:41.687Z", 
      "serverName": "rsg.pml.ac.uk-thredds-wms-CCI_ALL-v3.0-DAILY", 
      "server": {
         "Layers": [
            {
               "Name": "adg_412_bias", 
               "Title": "Bias of Absorption Coefficient for Dissolved and Detrital Material at 412 Nm.", 
               "Abstract": "Bias of absorption coefficient for dissolved and detrital material at 412 nm.", 
               "LastDate": "2015-12-31", 
               "FirstDate": "1997-09-04", 
               "EX_GeographicBoundingBox": {
                  "WestBoundLongitude": "-179.9791717529297", 
                  "NorthBoundLatitude": "89.97916412353516", 
                  "EastBoundLongitude": "179.9791717529297", 
                  "SouthBoundLatitude": "-89.97916412353516"
               }
            },
            ...
         ]
      }, 
      "provider": "Plymouth Marine Laboratory", 
      "owner": "pmpc1310.npm.ac.uk", 
      "contactInfo": {
         "person": "Remote Sensing Group", 
         "position": "", 
         "email": "rsgweb@pml.ac.uk", 
         "phone": "", 
         "address": ""
      }
   },
...
]
```

## Refresh WMS cache
### GET command
`/refresh_wms_cache?<options>`

#### Query parameters
| Parameter | Description |
| ---- | ---- |
| url | The WMS url for the server. |
| server |  Alternative to url. The server's name. |
| user | OPTIONAL. The username of the cache file owner, or 'global'. If omitted, defaults to the user making the request |

### Response
#### 200
- `Successfully updated <serverName> for <user>`

#### 400
- `Error: url wasn't specified or provided server name not found.`
  - You didn't provide a wms url, or the server name provided couldn't be found.
- `Error": "Could not find any loadable layers in the WMS file you provided.`

#### 401
- `Error: You must be an admin to refresh another user's config!`
  - You have tried to refresh another user's (or a global) config using a non-admin token.

#### 404
- `Error: Can't find config for provided url. If the file isn't yours, you must specify user=global or user=username.`

### Description
Refresh the cache for a server.

### Example
#### Code
```python
r = requests.get(api_url + 'refresh_wms_cache?server=rsg.pml.ac.uk-thredds-wms-CCI_ALL-v3.0-MONTHLY&user=global')
```
#### Response
```
Successfully updated rsg.pml.ac.uk-thredds-wms-CCI_ALL-v3.0-MONTHLY for domain.ac.uk
```