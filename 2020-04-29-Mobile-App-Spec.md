# 1G Mobile Design Spec

## Vision

Web application, to be developed initially with BGS as part of ODA, but for wider use and distribution/development by the wider community.  An application to allow users to access standards based view and download services through their phone.



## Must Do

* Be developed and deployed in under 10 weeks
* Use FOSS components as much as possible
* Public dev
* Permissive licence
* Connect to OGC web services 
* Search for location
* Select basemaps (OSM, Bing Sat)
* Display Legend (not in pop up in middle of screen)
* Add Data (OGC Web Services)
* Select Data from 1G registered Web Services (CSW support)
* Visualise WMS, WMTS, WFS (simple feature, multiple formats), KML (vector and raster by reference), GeoJSON (RFC 7946), CSV, GPX
    * These formats may be the output formats of an OGC web service GeoJSON, KML (vector), CSV, GPX
* Generate report (map view +) as JPG/PNG/PDF
* Simple Query of underlying data
* Be standards driven
* Have global coverage
* Export data
* Support EPSG:4326 and CRS:84

## May Do/Future

* Add User Data
    * by direct upload of GeoJSON, KML (vector), CSV, GPX
* Allow re-portrayal of services through dynamic query
* Allow re-portrayal of services through selected styles
* Split Screen Data Comparison 
* WPS support
* Support CZML
* 3D and 4D visualisation
* Ability to create story maps
* WCS/WCPS support
* Complex Query of underlying data
* Connect to non-OGC web services
* Switch projections
* Reprojection
* Ability to share maps via bookmarks
    * Share and save the environment you are working on to return to the same environment (like UKSO, TerriaJS, QGIS)
* Ability to share workspaces (via WMC or OWS context or other standard) 
    * To allow sharing cross platform (like OneGeology Portal as part of export import, could also be used as a bookmarking mechanism, like OneGeology Portal)

## Must Not Do

Use pop up windows to display info/legends

# Current Frameworks/Other Apps 

## Mapstor

https://mapstore.geo-solutions.it/mapstore/

Lightweight framework - Openlayers/Leaflet/React

https://github.com/geosolutions-it/MapStore2

Nice examaple - https://mapstore.geo-solutions.it/mapstore/#/viewer/openlayers/451 

Can't seem to add WFS which is a requirement. 

## Earth Explorer 3D Map

Built on TerriaJS

https://play.google.com/store/apps/details?id=com.app.earthexplorer 

Users can load local vector data to the map
Supported formats are:
* GeoJSON
* KML/KMZ
* GPX
* CZML
* CSV - Comma Separated Value Text file - with Latitude and Longitude or with known column/field names like state, zipcode,country and other regional mapping fields
* JSON Catalog files - data layers defined in a JSON file.
* Users can load online mapping services:
* ESRI Dynamic REST Mapping Services (MapServer, FeatureServer, ImageServer)
* OGC Mapping Services (WMS, WFS, WCS, WMTS)
* Raster Tile Servers - XYZ URL
* Vector Tile Server - XYZ URL

If users have Vector Data in other formats, they can upload to our server and have it converted and sent back to app/map as GeoJSON.

App Features:
* Measure Linear and Area
* Search and Geocode
* Raster Tile Basemap Picker - uses BING Maps, Open Street Map, CartoDB Basemaps, Stamen Basemaps, ESRI Basemaps
* Split/Map Swipe to compare layers
* Switch map between 3D Terrain, 2D or 3D Smooth
* Geolocation show your location on the map
* Tilt Map
* Rotate Map
* Table of Contents and Map Legend and ability to re-order data layers by dragging
* Displays Coordinates in Lat Long or UTM
* Drop Markers
* Copy Lat Long
* Ability to download tables from data loaded
* Zoom to Extent of Data
* Charting
* Timeslider on Spatialtemporal datasets
* Export/Print PNG/PDF of Map
* Share Link and Embed code
* View Metadata (data about data)
* Re-Order Table of Contents Items
* Search CKAN/CSW/SOCRATA OpenData Sites if Catalog file imported

![](https://lh3.googleusercontent.com/tT0K0tGLWlPVHqLbqm7iDvrr6ScwMZ02_22mrt-3lyxR3sxzmwYOuWqpAqD09_SO2hkx=w1920-h966)
![](https://lh3.googleusercontent.com/KDi5YX3zQ-E30m5mtb_mx0VCK6dInoBPIXJ7R6lfY4KJ7cQalKTUPk3Mtq16nd3H6wk=w1920-h966)
![](https://lh3.googleusercontent.com/N9yKSqBt7mpCjXQ__LDvMEeDQ_QLEBH2y-_ivCGQYyax_NpVk3F_VQNK3H8q2tmKF00=w1920-h966)
![](https://lh3.googleusercontent.com/wnU6BlzLPQjx7zbU8jviZcIXyajGekbdkIezvQOKdXl6mQWuczuSsRqsz8DctY6x79I=w1920-h966)
![](https://lh3.googleusercontent.com/N0WBuDdofi-gO0GjLri9FfjF_14tLoPReCaf8I63s022FZoAOiXODubGVjCOASSPhA=w1920-h966)

## Rockd

Made by University Wisconsion MacroStrat group
 
https://play.google.com/store/apps/details?id=org.macrostrat.rockd 

Features:
- Instant access to geologic and geographic summaries of your current location via a Dashboard
- Interactive global access to more than 140 geologic maps, with more being added weekly
- See your past location and explore paleogeographic maps from C.R. Scotese and GPlates
- Explore published literature containing mentions of mapped geologic units (when available) via GeoDeepDive
- Elevation data for most points on Earth from SRTM, GMTED, NED and ETOPO1
- Add your own field observations even offline; tag features from Macrostrat and the Paleobiology Database
- Record strike/dip or trend/plunge for geologic features, using your phone's compass
- Track your progress through the geologic record privately, or share it with others
- See the public activity of other users and share your own and other public checkins using unique URLs

![](https://lh3.googleusercontent.com/u_i8UyMRkE7Ka-SPxtd30vzYtefjN7xhzdp5r4je0i96578j6Vh7D8DYwF2Xtc-XMg=w1920-h966)
![](https://lh3.googleusercontent.com/inraKZxPf-BbXHr30AYlFI3QCGbQAZICe1AOFgbhnxWhTTKyBxaeNJ3FC5129dM4jEo=w1920-h966)
![](https://lh3.googleusercontent.com/T1VSJ6FT-bD4XWe9OlSmre2cdswylJAlRjz5pvRqmsXs1MMyKg2yzp1XVyIfjZxlNg=w1920-h966)
![](https://lh3.googleusercontent.com/Qu6kITrZImHwAc64hSCEcpMAEmVA71nrWPmXKMRHfBO92GYU4LhEWhi5luRUAlpI7FU=w1920-h966)

## TerraJS/TerriaMap

https://terria.io/
https://github.com/TerriaJS/terriajs

Technical

    Built in ECMAScript 2015, compiled with Babel to ES5.
    Supports IE9 and later. A few features require IE11+.
    TerriaJS Server component runs in NodeJS and provides proxying for web services that don't support CORS or require authentication.
    Dependencies are managed in NPM and assembled using WebPack.


Features

    * Nested catalog of layers which can be independently enabled to create mashups of many layers.
*     Supports GeoJSON, KML, CSV (point and region-mapped), GPX and CZML file types natively, and others including zipped shapefiles with an optional server-side conversion service.
*     Supports WMS, WFS, Esri MapServer, ABS ITT, Bing Maps, OpenStreetMap-style raster tiles, Mapbox, Urthecast, and WMTS item types.
*     Supports querying WMS, WFS, Esri MapServer, CSW, CKAN and Socrata services for groups of items.
*     3D globe (Cesium) or 2D mode (Leaflet). 3D objects supported in CZML format.
*     Time dimensions supported for CSV, CZML, WMS. Automatically animate layers, or slide the time control forward and backward.
*     Drag-and-drop files from your desktop to the browser, for instant visualisation (no file upload to server required).
*     Wider range of file types supported through server-side OGR2OGR service (requires upload).
*     All ASGS (Australian Statistical Geographic Standard) region types (LGA, SA2, commonwealth electoral district etc) supported for CSV region mapping, plus several others: Primary Health Networks, Statistical Local Areas, ISO 3 letter country codes, etc.
* Charting - Easily analyse the underlying data from map features or external sources, using rich and interactive charts, and export the results. 
*     Users can generate a reusable URL link of their current map view, to quickly share mashups of web-hosted data.
* Comparison tools - Compare your datasets using the image splitter and date picker. Works best to compare data at different points in time, or different datasets.
* LIVE DATA CATALOGUES - Present a dynamic catalogue for existing WMS, ArcGIS, CKAN, CSW, Socrata, WMTS of WFS server, curate the catalogue by hand, or use any combination thereof.

### Deployent Option? 

Can we use https://cordova.apache.org/ to quickly package a an existing wep app like TerriaMap...?

## OneGeology Portal

http://portal.onegeology.org/OnegeologyGlobal/ 

### Current Web Portal Features

#### Find maps

Search by geographic region or thematic keyword
Go to location by user selection (zoom in/out, drawn bounding box, coordinate entry, gazetteer)
Automatic loading of maps depending on scale or region
Choice of base maps

#### View maps 

(internal ~ layers registered in the catalogue and external ~ public services)
WMS ~ GetCapabilities, GetMap, GetFeatureInfo (HTML response), GetLegendGraphic
WCS ~ GetCapabilities, GetCoverage.

As well as default view of maps 
Access service metadata
View legends
Query/reportrayal of WMS layers, using generated SLD.
Qury complex feature WFS (associated with WMS)

#### Reproject maps 

(EPSG:3031, EPSG:3034, EPSG:3413, EPSG:3857, EPSG:4258, EPSG:4326)
2-D Globe and planar views (CRS:84) for WMS

#### Save maps

for sharing and resuse in the portal and/or view elsewhere.
WMC ~ Save (WMS layers as WMC), load WMC layers (internal and external data sources)
KML ~ Save KML (WMS layers as image source, not as vectors
