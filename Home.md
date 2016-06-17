# GIS Portal #

The [GIS portal](https://github.com/pmlrsg/GISportal) is a web-based visualisation and analysis tool for examining geospatial data that is available via Web Map Service (WMS) and Web Coverage Service (WCS)

The GIS portal was developed as part of the [European Commission FP7](http://cordis.europa.eu/projects/rcn/100881_en.html) project OpEc, and its development continues with eartH2Observe as well as other sources of development investment or sponsorship of particular features.

## Example Instances ##
> You can find a full list of example instances of the GISportal software at http://pmlrsg.github.io/GISportal

## Overview ##

The portal is composed of three parts. A web frontend written with **HTML**, **CSS** and **JavaScript**, a middleware written in **Node.js**, and a plotting and data extraction library written in **Python** that provides the analysis tools. 

### Web Frontend ###
Javascript source: **src/**  
Javascript Libs: **html/js-libs/**  
Our CSS: **src/css/** 
Our Images: **html/img/**  
HTML: **src/index.html** and **src/templates/**

### Middleware ###

Written in **Node.js**, the middleware facilitates communication between the backend **OGC WxS** services and the web frontend. 

## Installation/Setup/Config
- [Installation](https://github.com/pmlrsg/GISportal/wiki/Installation)
- [Docker setup](https://github.com/pmlrsg/GISportal/wiki/Docker)
- [Configuration](https://github.com/pmlrsg/GISportal/wiki/Config) - [client](https://github.com/pmlrsg/GISportal/wiki/Config#configjs), [server](https://github.com/pmlrsg/GISportal/wiki/Config#config-serverjs), [global](https://github.com/pmlrsg/GISportal/wiki/Config#global-config-serverjs)
- [How to create a View](https://github.com/pmlrsg/GISportal/wiki/Views)
- [Additional Indicator Information](Additional Indicator Information)
- [How to add vector layers](https://github.com/pmlrsg/GISportal/wiki/Vector-Layers)
- [Analytics setup](https://github.com/pmlrsg/GISportal/wiki/Analytics)

## Instructions
- [How to manage layers using admin panel](https://github.com/pmlrsg/GISportal/wiki/Admin-Panel)
- [Contributing to the repo](https://github.com/pmlrsg/GISportal/wiki/How-To-contribute)
