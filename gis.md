###[OGC] (www.opengeospatial.org) Open Geospatial Consortium

####OGC Standard:
* ARML 2.0
* CityGML
* Geo API
* Geography Markup Language (GML) (OpenGIS)
* KML (Google)
* Styled Layer Descriptor (SLD) (OpenGIS)
* Web Map Service (WMS) (OpenGIS)
* GeoTools: [Open Source Java GIS Toolkit] (www.geotools.org)

####[GeoServer] (www.geoserver.org): Open Source server for sharing geospatial data
#####Based on Open Standards:
* WCS 1.0
* WMS 1.1.1
* WFS 1.0
#####Requires:
* JDK
* Tomcat
#####Supported data format:
* Shape file
* GeoTiff
* csv
* KML
* PostGIS
* Oracle (require extra driver)
* Microsoft SQL Server (require extra driver)

###[uDig](udig.refractions.net): User-friendly Desktop Internet GIS
Provide a complete Java solution for desktop GIS data access, editing, and viewing.
Shapefile format (https://zh.wikipedia.org/wiki/Shapefile)

gospatial vector data format for geographic information system (GIS) software.
developed and regulated by ESRI (Environmental Systems Research Institute)
contents:
Shapefile shape format (.shp)
Shapefile shape index format (.shx)
Shapefile attribute format (.dbf)
Shapefile spatial index format (.sbn)
Shapefile projection format (.prj)
Shapefile alternative quadtree spatial index used by MapServer and GDAL/OGR software (.qix)
MapInfo TAB format (https://en.wikipedia.org/wiki/MapInfo_TAB_format)

popular geospatial vector data format for GIS software
develped and regulated by MapInfo Corporation (proprietary format)
ThailandBMA uses TAB format, character encoding format (TIS-620, https://en.wikipedia.org/wiki/Thai_Industrial_Standard_620-2533)
Convertion from TIS-620 to UTF-8: thaiconv (www.lyndonhill.com/Projects/thaiconv.html)


####Error: "form too big" error when submit too large style file
The default value is 20000.
Create a file "`jetty-web.xml`" in `<Geoserver>\webapps\geoserver\WEB-INF` folder. Contents:

```xml
<?xml version="1.0"?>  
<!DOCTYPE Configure PUBLIC "-//Mort Bay Consulting//DTD Configure//EN" "http://jetty.mortbay.org/configure.dtd">  
<Configure id="WebAppContext" class="org.mortbay.jetty.webapp.WebAppContext">  
  <Set name="maxFormContentSize" type="int">600000</Set>  
</Configure>
```