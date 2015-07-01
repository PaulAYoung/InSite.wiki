# Configuration

InSite is customized through configuration files that are located in the www/config folder. The files are commented to inform you on what various options do, but some of the most important ones will be gone over here. 

## config.js

This file is used to set the name and description of your site, tell it where to fetch data from, identify tours, and highlight filters. 

### Important Options
* url: This is the url of the api endpoint for the Local Ground project that hosts your data. You should use the jsonp endpoint for this. 
* appTitle: What you want the app to be called in the welcome screen. 
* appDescription: A short description. 
* tagStyles: list of tags that will receive special styling. The tags listed here must have matching configuration done in the config.css file (see below)
* tours: A list of objects representing the names of filters you have created along with the filters that are used to identify sites in the tours. 
* mapOpts: Object containing configuration for the map
    * startLoc: object holding the lat/lon where the map should be centered when app first loads
    * startZoom: initial zoom level
    * tileUrl: url for tileserver you want to use. 
* highlightedFilters: list of objects for filters that should be suggested in app search menu. You can set a display name as well as the actual filter to be used. 
* startFilter: filter that is applied when the app is first loaded. 
 
## config.css

This file allows you to customize some colors of UI elements. Look at the comments to see what the various settins will change. 

## Setting custom tag styles
You can customize the look of markers for sites with a particular tag. To do this, the tag must be listed in the tagStyles option in config.js. This will cause InSite to apply a class with the tags name to map markers with that tag. So, if you add "art" to tagStyles, all markers for sites marked art will have an "art" class added to them. 

You must also create a corresponding css rule in config.css to tell InSite how to style that tag. To set the fill color for art markers you have the following section in your config.css file. 

    .insite-map-marker.art
    {
        fill: #9495E8;
    }
