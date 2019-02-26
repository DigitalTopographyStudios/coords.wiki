# Web Mapping Libraries

* [LeafletJS](http://leafletjs.com/) - JavaScript library for interactive maps
    * Plugins
        * [georaster-layer-for-leaflet](https://github.com/GeoTIFF/georaster-layer-for-leaflet)
        * [leaflet-geotiff](https://github.com/stuartmatthews/leaflet-geotiff) - A LeafletJS plugin for displaying geoTIFF raster data.
* [MapboxGL](https://www.mapbox.com/mapbox-gl-js)
* [Tangram](https://github.com/tangrams/tangram) - [Mapzen](http://mapzen.com)'s interactive mapping library
* [OpenLayers](https://openlayers.org/)
  * [ol-ext](https://viglino.github.io/ol-ext/)
  * [awesome-openlayers](https://github.com/webgeodatavore/awesome-openlayers) - "Awesome" OpenLayers resources from [webgeodatavore](https://github.com/webgeodatavore)
  * Books
      * [Mastering OpenLayers 3](https://www.packtpub.com/web-development/mastering-openlayers-3) - Book by Gábor Farkas
          * [GaborFarkas/mastering_openlayers3](https://github.com/GaborFarkas/mastering_openlayers3) - Examples from [Mastering OpenLayers 3](https://www.packtpub.com/web-development/mastering-openlayers-3)
   * [ol3-games](https://viglino.github.io/ol3-games/index.html) - Plugins to make games with OpenLayers
* [D3 Geo](https://github.com/d3/d3-geo)

* [CartoJs](https://carto.com/developers/carto-js/) - JavaScript library that interacts with different [CARTO](https://carto.com) APIs. It is part of the CARTO Engine ecosystem.
* [Google Maps Platform - Maps](https://cloud.google.com/maps-platform/maps/) - Customized, static and dynamic maps, Street View imagery, and 360° views.
* [MapQuestJS](https://developer.mapquest.com/documentation/mapquest-js) - JavaScript library for interactive maps, geocoding, directions, and traffic. MapQuest.js is powered by the MapQuest APIs and integrates with [LeafletJS](http://leafletjs.com/)
* [HERE Maps Javascript API](https://developer.here.com/develop/javascript-api) - Integrate interactive maps and advanced HERE features into your applications

* [Kartograph](https://kartograph.org/) - Simple and lightweight framework for building interactive map applications
    * [Kartograph.py](https://github.com/kartograph/kartograph.py) - A powerful Python library for generating beautiful, Illustrator-friendly SVG maps.
    * [Kartograph.js](https://github.com/kartograph/kartograph.js) - A JavaScript library for creating interactive maps based on Kartograph.py SVG maps.
* [Modest Maps](http://modestmaps.com/)
* [Polymaps](http://polymaps.org/) - Polymaps is a free JavaScript library for making dynamic, interactive maps in modern web browsers.
* [KothicJS](https://github.com/kothic/kothic-js)
* [jHere](https://github.com/mmarcon/jhere) - Simple but powerful map API in the form of a jQuery (or Zepto.JS) plugin.
* [mapscii](https://github.com/rastapasta/mapscii) - Vector powered ascii web Maps in your terminal


* [elasticterrain](http://elasticterrain.xyz) - Brief ephemeral animations shear the terrain and use motion to enhance depth perception. 

* [SMALLWORLD.JS](http://mikefowler.me/smallworld.js/) - Utility for generating map overviews using GeoJSON and HTML Canvas

* [flutter_map](https://github.com/apptreesoftware/flutter_map) - A [Flutter](https://flutter.io/) implementation of leaflet.

* [Mappa.js](https://mappa.js.org/) - A library to facilitate work between the canvas element and existing map libraries and APIs. It provides a set of tools for working with static maps, interactive tile maps and geo-data among other tools useful when building geolocation-based visual representations.

### Static Maps

* [Stickymap](https://github.com/tschaub/stickymap) - Sticky maps are maps that are not slippy maps. Meaning, if you want to use tiles or imagery that are typically rendered in a slippy map, but you don't need users to be able to interact with the rendered map, create a sticky map. Uses OpenLayers.

* [static-map](https://github.com/rzoller/static-map) - Render map tiles in a canvas, given a slippy map tile URL.

* [tiny-map](https://github.com/2gis/tiny-map) - A tiny script for displaying a static map with tiles

* [StaticMaps](https://github.com/StephanGeorg/staticmaps) - A node.js library for creating map images with polylines, polygons and markers.

* [mapbox_static_helper](https://github.com/JuanIrache/mapbox_static_helper) - Provides urls and pixel positions for loading MapBox's static (square) tiles and create a bigger image



## Tools

### GeoJSON
* [tmcw/awesome-geojson](https://project-awesome.org/tmcw/awesome-geojson) - GeoJSON utilities that will make your life easier.


### Web Tiles

* [List of OSM-based services](http://wiki.openstreetmap.org/wiki/List_of_OSM-based_services)


#### Tile Servers

* [TileServer GL](https://github.com/klokantech/tileserver-gl) - Vector and raster maps with GL styles. Server side rendering by Mapbox GL Native. Map tile server for Mapbox GL JS, Android, iOS, Leaflet, OpenLayers, GIS via WMTS, etc.
* [kartotherian](https://github.com/kartotherian/kartotherian) - Maps Tile service for [Wikipedia Maps](https://www.mediawiki.org/wiki/Maps)
* [TileStrata](https://github.com/naturalatlas/tilestrata) - Pluggable "slippy map" tile server that emphasizes code-as-configuration built with Node.js
* [tileserver-php](https://github.com/klokantech/tileserver-php) - [MapTiler](https://www.maptiler.com/) and MBTiles maps via WMTS for PHP. 

#### Vector Tiles
* [Node.js tile server](https://github.com/victorparmar/tile-server) - Basic implementation of a node.js based vector tile server with data being served out of a postgis db
* [Tegola](http://tegola.io/) - An open source vector tile server written in Go
* [mapbox/tippecanoe](https://github.com/mapbox/tippecanoe) - Build vector tilesets from large collections of GeoJSON features.
* [PostGIS - ST_AsMVT](https://postgis.net/docs/ST_AsMVT.html) - Return a Mapbox Vector Tile representation of a set of rows corresponding to a Layer in [PostGIS](https://postgis.net/)
    * [openmaptiles/postserve)](https://github.com/openmaptiles/postserve) - Use the ST_AsMVT function to render tiles directly in Postgres
* [Hoverboard](https://github.com/madd512/hoverboard) - Render vector tiles on canvas with leaflet.
* [mapbox/awesome-vector-tiles](https://github.com/mapbox/awesome-vector-tiles) - Awesome list of implementations of the Mapbox Vector Tile specification
* [mapbox/tilelive](https://github.com/mapbox/tilelive) - Fast interface to tiles with pluggable backends
* [tilescraping](https://github.com/JasonSanford/tilescraping) - A guide for scraping map tiles on the web. The scripts use tl, a command line utility for tilelive.
* [tl](https://github.com/mojodna/tl) - A command line alternative to tilelive that supports streaming copies and static image rendering.
* [tilezen](https://github.com/tilezen) - Open source tiles and libraries, sponsored by Mapzen
    * [tapalcatl](https://github.com/tilezen/tapalcatl) - A "metatile server", which takes requests for a specific single format and tile coordinate and makes a request upstream for a "metatile" or bundle of tiles which contains the tile originally requested.
* [Windshaft map tiler](https://github.com/CartoDB/Windshaft) - A Node.js map tile library for PostGIS and torque.js, with CartoCSS styling.
* [Torque](http://cartodb.github.com/torque/) - Temporal mapping for CARTO,  render big, timeseries or categorical data in the client.
    * [Torque github](https://github.com/CartoDB/torque)

#### Tile sets

* [Tile servers](http://wiki.openstreetmap.org/wiki/Tile_servers) - List of tile servers from OSM
* [OpenMapTiles.org](https://openmaptiles.org/) - Open-source maps made for self-hosting
    * [OpenMapTiles.com](https://openmaptiles.com/) - Self-hosted maps
* [OpenTopoMap](https://www.opentopomap.org) - Topographic map generated from the data in the OpenStreetMap and SRTM elevation data


#### Tools
* [marblecutter](https://github.com/mojodna/marblecutter) - Standalone Python / Flask and Lambda-based dynamic tiler for S3-hosted GeoTIFFs.
* [Rio-tiler](https://github.com/mapbox/rio-tiler) - Rasterio plugin to serve Mercator tiles from landsat, sentinel or other AWS hosted raster, from Mapbox
* [landsat-tiler](https://github.com/mapbox/landsat-tiler) - Create a highly customizable serverless tile server for Amazon's Landsat Public Dataset. This project is based on rio-tiler python library.
* [MapTiler](https://www.maptiler.com/) - Prepare and publish your own zoomable maps
* [Maperitive](http://maperitive.net/) - Desktop application for drawing maps based on OpenStreetMap and GPS data. 
* [TileCloud](https://github.com/camptocamp/tilecloud) - A powerful utility for generating, managing, transforming, and visualizing map tiles in multiple formats.
* [TileCache](http://tilecache.org/) - Web Map Tile Caching with Python-based WMS-C/TMS server.
* [GeoWebCache](http://geowebcache.org/) - Java web application used to cache map tiles coming from a variety of sources such as OGC Web Map Service (WMS)
* [MapProxy](https://mapproxy.org/) - An open source proxy for geospatial data. It caches, accelerates and transforms data from existing map services and serves any desktop or web GIS client.
* [tilegarden](https://azavea.github.io/tilegarden/) - Serverless raster and vector map tile generation using Mapnik and AWS Lambda from Azavea
    * [tilegarden github](https://github.com/azavea/tilegarden)

### Tile / WMS / downloaders & scrapers
* [leaflet-offline](https://github.com/robertomlsoares/leaflet-offline) - A Leaflet library that downloads map tiles and uses them offline.
* [OSM-Tiles-Downloader](https://github.com/Gil-Epshtain/OSM-Tiles-Downloader) - Download Open-Street-Map Tiles from the OSM server
* [Map-tile-downloader](https://github.com/Nakadale/Map-tile-downloader) - map tile dowenloader for pgs
* [speedy-tile-downloader](https://github.com/aecavac/speedy-tile-downloader) - Java tile downloader
* [tile-downloader](https://github.com/mapswipe/tile-downloader) - Takes a latitude, longitude, and tile zoom level for a given tile server and outputs a tile URL.
* [Map-Tile-Downloader](https://github.com/collinprice/Map-Tile-Downloader) - PHP utility for downloading map tiles around a given gps coordinate.
* [https://github.com/nst/gmap_tiles](https://github.com/nst/gmap_tiles) - Python utility to download and merge Google Maps tiles
* [Tilescraping](https://github.com/JasonSanford/tilescraping) 
* [the-ultimate-tile-stitcher](https://github.com/stamen/the-ultimate-tile-stitcher) - Scrape and stitch tiels
* [Tile downloading OSM Wiki](https://wiki.openstreetmap.org/wiki/Category:Tile_downloading)
* [wms-downloader](https://github.com/stadt-bielefeld/wms-downloader) - NodeJS WMS downloader
* [WMS Downloader](http://geotrix.eu/) -  Download map tiles from Web Map Services (WMS) for ArcGIS or Windows. (Paid)
* [Taho](https://wiki.openstreetmap.org/wiki/Taho) - Download tool for osm-Tiles and vector maps for offline map tools.
* [Google Maps Tile Investigator](https://www.magnetforensics.com/free-tool-google-maps-tile-investigator/) - Download coordinates and investigate Google Maps tiles 
* [ianwcarlson/map-tile-downloader](https://github.com/ianwcarlson/map-tile-downloader) - 
NodeJS module that calculates a square area and downloads all the map tiles contained in that area at the specified zoom levels.
    * [chriswhong/map-tile-downloader](https://github.com/chriswhong/map-tile-downloader) - Fork of [Ian Carlson's ](https://github.com/ianwcarlson) [map-tile-downloader]((https://github.com/ianwcarlson/map-tile-downloader)
* [TileDownloader](https://sourceforge.net/projects/tiledownloader/) - A windows program for bulk downloading selections of OpenStreetMap tiles from selected servers. Written in Visual Basic.
* [Mobile Atlas Creator](http://mobac.sourceforge.net/) - Welcome to Mobile Atlas Creator
Mobile Atlas Creator (formerly known as TrekBuddy Atlas Creator) is an open source (GPL) program which creates offline atlases for GPS handhelds and cell phone applications like TrekBuddy, AndNav and other Android and WindowsCE based applications.
* [OSMtiledownloader](https://wiki.openstreetmap.org/wiki/OSMtiledownloader) - Windows application for downloading OSM tiles from an area defined by a GPX track.
* [JTileDownloader](https://wiki.openstreetmap.org/wiki/JTileDownloader) - Java application for downloading OSM tiles. 

## Services
* [MapTiler Tile Hosting](https://www.tilehosting.com/) - Map hosting service compatible with most of the popular mapping components 

## Resources:

* [OSGeo A Comprensive list of web mapping toolkits](https://wiki.osgeo.org/wiki/A_comprehensive_list_of_webmapping_toolkits)
* [13 JavaScript Libraries to Create Interactive & Customized Maps](http://www.hongkiat.com/blog/javascript-libraries-for-interactive-maps/) Hongkiat Article
* [50 JavaScript Libraries and Plugins for Maps](http://techslides.com/50-javascript-libraries-and-plugins-for-maps) - TechSlides article
* [OSM Wiki - Frameworks](https://wiki.openstreetmap.org/wiki/Frameworks)
* [Top 19 geovisualization tools, APIs and libraries that will let you create beautiful web maps](http://geoawesomeness.com/top-19-online-geovisualization-tools-apis-libraries-beautiful-maps/) - [Geoawesomeness](http://geoawesomeness.com) article

* [The Hitchhacker’s Guide To Tiled Maps](http://www.liedman.net/tiled-maps/) - Introduction to the concept of tiled maps

## Story Maps and Interactive Data Visualizations

* [StoryMapJS](https://storymap.knightlab.com/) - StoryMapJS is a free tool to help you tell stories on the web that highlight the locations of a series of events. 
* [Odyssey.js](https://cartodb.github.io/odyssey.js) - A simple way for journalists, designers, and creators to weave interactive stories
* [ArcGIS Story Maps](https://storymaps.arcgis.com/en/)
* [Storymap.js](https://github.com/jakobzhao/storymap) - A javascript library for storytelling with web maps.

TODO: Comparison Table