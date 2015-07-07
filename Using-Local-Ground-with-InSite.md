InSite uses Local Ground as a backend and CMS for content. There a a few rules governing how content in Local Ground is used by InSite

### Media must be attached to markers
Markers are way InSite identifies places of interest. Consequentially, photos or audio not attached to a marker will not be accessible through InSite. If you position photos/audio on the map independently, these locations will be ignored and the media appear at the marker it is associated with. 

### Attributes
This is the way InSite will use the various attributes set through Local Ground
* Markers
    * name: the name of the location
    * caption: a short description of the location
    * tags: a comma separate list of tags for the location. This is used for styling and searching.
    * color: THIS IS NOT USED. Marker color should be set using the config files. 

### Creating labels/ text on the map
To place some text on the map, for example to give a name to an area on the map, just add a marker in LocalGround that is tagged "label". This will cause the name of the marker to appear on the map rather than a normal marker. These markers are not removed by filters and the caption and any media associated with them will not be used. 