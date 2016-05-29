## [[Installation]] ##

Details of the how to install Loader on Windows including its dependencies.

## [[Configuration Examples]] ##

Examples of how to configure Loader to support different output formats and datasets.

## QGIS Plugin ##

Saber and Pete at [Lutra](www.lutraconsulting.co.uk/) have put together a [QGIS](http://qgis.org) plugin that provides a UI to Loader which is available here: www.lutraconsulting.co.uk/resources/ostranslator together with QGIS compatible styling. It currently supports output in ESRI Shapefile format with some QGIS specific attributes to make rendering labels simple.

## Styling ##

Once you've loaded the data via Loader you may want to render it in something like QGIS or MapServer.

The [Ordnance Survey/OSMM-Topography-Layer-stylesheet] (https://github.com/OrdnanceSurvey/OSMM-Topography-Layer-stylesheets) repository contains style sheets for OS MasterMap Topography Layer for QGIS, MapServer & ESRI.

Other style sheets can be found here [https://www.ordnancesurvey.co.uk/resources/carto-design/cartographic-stylesheets.html} (https://www.ordnancesurvey.co.uk/resources/carto-design/cartographic-stylesheets.html)

### QGIS Styles ###

The [Lutra OS Translator page](www.lutraconsulting.co.uk/resources/ostranslator) includes links to QGIS styles for OS MasterMap compatible with the plugin. 
The [QGIS-UK/Style](https://github.com/QGIS-UK/Styles) repository contains QGIS styles for OS MasterMap and OS VectorMap Local.


### MapServer ###

A sample MapServer mapfile for OS MasterMap is in the extras directory of the main Loader repository.

## w3g Talk 2011-09-20 ##

A brief [[talk at w3g]] unconference in Nottingham prior to the AGI Conference by [@_walkermatt](http://twitter.com/_walkermatt).

## OS MasterMap National Load ##

Tim Martin at the Ordnance Survey provided details of using Loader to load national cover of OS MasterMap into PostgreSQL over on the OSGeo UK mailing list: http://lists.osgeo.org/pipermail/uk/2011-August/000422.html
