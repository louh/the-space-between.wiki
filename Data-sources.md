There's no worldwide accepted standard for curb edge datasets. They may even be named differently. Here are different terms that refer to similar data for our purposes:

- Planimetric data
- Road casings
- Curb edges
- Edge of pavement
- Road bed
- Roadway area
- Right of way
- Double line streets

Please add potential data sets below.

## United Kingdom

**[Ordnance Survey MasterMap Topography Layer](https://www.ordnancesurvey.co.uk/business-and-government/products/topography-layer.html)**. Street area polygons are represented in the data. This data is not open.

## United States

### Austin, Tex.

  - [Double line streets](ftp://ftp.ci.austin.tx.us/GIS-Data/Regional/regional/double_line_streets_2013.zip). Contiguous polygons of roadbeds. Some neighborhoods are not connected. Via [City of Austin GIS](ftp://ftp.ci.austin.tx.us/GIS-Data/Regional/coa_gis.html). [Metadata](ftp://ftp.ci.austin.tx.us/GIS-Data/Regional/regional/double_line_streets_2013.txt).
    **Last updated:** 2013.
    **Format:** Shapefile.
  - [Paved areas](ftp://ftp.ci.austin.tx.us/GIS-Data/Regional/regional/paved_areas_2013.zip). Sidewalks, parking lots, etc, not in the roadbed. [Metadata](ftp://ftp.ci.austin.tx.us/GIS-Data/Regional/regional/paved_areas_2013.txt).
    **Last updated:** 2013.
    **Format:** Shapefile.
  - [Driveways](ftp://ftp.ci.austin.tx.us/GIS-Data/Regional/regional/driveways_2013.zip). [Metadata](ftp://ftp.ci.austin.tx.us/GIS-Data/Regional/regional/driveways_2013.txt).
    **Last updated:** 2013.
    **Format:** Shapefile.
  - Full planimetric data is also available, but it's very large.

### Cambridge, Mass.

  - [Curbs](https://github.com/cambridgegis/cambridgegis_data/blob/master/Basemap/Curbs/BASEMAP_Curbs.geojson).
Non-continuous lines, indicating curb edges, minus curb cuts: driveways, wheelchair ramps, and so on, and also curbs that were not visible when it was compiled from flyover imagery ([source](https://twitter.com/CambridgeGIS/status/707549875655864322)).
    **Last updated:** 2010.
    **Format:** GeoJSON.
  - [Sidewalks](https://github.com/cambridgegis/cambridgegis_data/blob/master/Basemap/Sidewalks/BASEMAP_Sidewalks.geojson).
  - [Roads](https://github.com/cambridgegis/cambridgegis_data/blob/master/Basemap/Roads/BASEMAP_Roads.geojson). Polygons!

### Chicago, Ill.

  - [Curb lines](https://data.cityofchicago.org/Transportation/Boundaries-Curb-Lines/5gv8-ktcg).

### Miami-Dade County, Fla.

  - [Edge of Pavement](http://gis.mdc.opendata.arcgis.com/datasets/ddd5b66ef6894b9cb57560764b5b6d88_0?geometry=-81.818%2C25.335%2C-78.072%2C26.077). "A line layer containing the edge of street/road pavement as defined as the outline of publicly traveled streets or roads. The line digitized for the edge of a paved street is the actual edge of pavement, including any paved shoulder."
    **Last updated:** 2001.
    **Format:** Shapefile.
    **License:** Unknown.

### Milwaukee, Wis.
  - [Topo/planimetric data download](http://mclio.maps.arcgis.com/apps/SimpleViewer/index.html?appid=9d71b12ae08440b7af1d092a64b22cb3). Select a square mile area, then select a Topo/Planimetric download, which includes curb edges and more (e.g. tree beds, sidewalks).
    **Formats:** DWG, GeoDatabase.

### New York City, N.Y.

  - [Pavement Edges](https://data.cityofnewyork.us/Environment/New-York-City-Pavement-Edges/x9uq-u3qs). Aka curblines.
  - [Sidewalk Features](https://data.cityofnewyork.us/City-Government/Sidewalk-Features/vfx9-tbb6). This is the area for sidewalks (curblines + inside edge of sidewalk).
  - [Roadbed](https://data.cityofnewyork.us/City-Government/Roadbed/xgwd-7vhd). This contains shapes of the asphalt area. There are separate shapes for each leg of road and intersection.
  - [NYC Planimetrics metadata](https://github.com/CityOfNewYork/nyc-planimetrics/blob/master/Capture_Rules.md#open-space). Look at details for curbs, pavement edges, roadbeds, medians, intersections, and sidewalks.
  - [NYC Street Map](https://streets.planning.nyc.gov/). Street features map the edge between parcels and rights-of-way. Street centerlines attributes contain approximate values for right-of-way width (labeled as "street width"). Features can be downloaded as shapefiles for the entire city or individual views.
  - Extra credit:
      - [TreeKit street trees and tree beds](http://treekit.org/map/). Super complete street tree information for some neighbourhoods.
      - [NYC Parks Tree Map](https://tree-map.nycgovparks.org/#treeinfo-183882). NYC Parks official dataset. This is live data.
  - Examples: [NYCityMap](http://maps.nyc.gov/doitt/nycitymap/?z=8&p=990753,205789&c=GISBasic).

### Philadelphia, Pa.

  - [Curb edges](http://www.pasda.psu.edu/uci/MetadataDisplay.aspx?entry=PASDA&file=PhiladelphiaCurbEdges201201.xml&dataset=169). Polygons representing the area of drivable pavement citywide, as well as interior non-street polygons.
    **Last updated:** 2004. (There should be an update... soon?)
    **Format:** Shapefile.
    **License:** Unknown.

### Pittsburgh, Pa.

  - [Curbs](http://pittsburghpa.gov/dcp/gis/gis-data-new). Download and look inside the "Planimetric data" or "Transportation data" datasets.
    **Last updated:** 2009.
    **Format:** Shapefile, CAD.
    **License:** "Use restrictions: none." [GIS Disclaimer](http://pittsburghpa.gov/dcp/gis/gis-disclaimer).

### Raleigh, N.C. (Wake County)
  
  - [Edge of pavement](http://data.wake.opendata.arcgis.com/datasets/90fb6fc095de4af7847cb2ac33f599c0_25). Mostly contiguous polygons, chunked up by tile. View the layer in their [ArcGIS Web viewer](https://www.arcgis.com/home/webmap/viewer.html?url=https%3A%2F%2Fmaps.raleighnc.gov%2Farcgis%2Frest%2Fservices%2FServices%2FOpenData%2FMapServer%2F25&panel=gallery&suggestField=true), and [rendered on the GIS portal](http://maps.raleighnc.gov/iMAPS/index.html)).
    **License:** [Open Raleigh Data Policy](https://data.raleighnc.gov/terms). This is a disclaimer, not a license.

### San Francisco, Calif.

  - [Curbs and islands](https://data.sfgov.org/Geographic-Locations-and-Boundaries/City-curbs-and-islands-Zipped-Shapefile-Format-/nvxg-zay4?).
  - [Sidewalk widths](https://data.sfgov.org/City-Infrastructure/Sidewalk-Widths-Based-on-2014-Study-/u2mj-9tkn), including actual widths and recommended widths.

### Sandy Springs, Georgia.

  - [Buildings, Pavement, Bridges](http://data.coss.opendata.arcgis.com/datasets/eb2c078ee8384dfa99a3fa621c08ee68_102). The field “Layer” delineates if the record is a bridge, building, or road as digitized form aerial photography in 2013.

### Santa Monica, Calif.

  - [Curbs](https://github.com/CityofSantaMonica/GIS/blob/master/streets/right-of-way.geojson). Non-continuous curb lines.
  - [Right of way](https://github.com/CityofSantaMonica/GIS/blob/master/streets/right-of-way.geojson). A single polygon representing the asphalt area.

### Virginia Beach, Va.

  - [Road edges](http://gis.data.vbgov.com/datasets/6f4d45b4c360453da268ee4f8d1a963e_0).

### Washington, D.C.

  - [Roadway area](http://opendata.dc.gov/datasets/e8299c86b4014f109fedd7e95ae20d52_61). Roads dataset contains shape area layer.
  - [Sidewalks](http://opendata.dc.gov/datasets/2347fa1f3fd9412dbf11aa6441ddca8b_83).
  - More information.
     - [Vector Property Geodatabase](http://vpm.dc.gov/). [About](http://www.esri.com/news/arcnews/fall12articles/us-capitals-parkland-to-population-ratio-ranks-high.html).

## Canada

### Victoria, BC

  - [Curbs outline shapefile](http://vicmap.victoria.ca/_GISData/CurbsSHP.zip) from the City of Victoria's [Open Data Catalogue](http://www.victoria.ca/EN/main/city/open-data-catalogue.html)

### Vancouver, BC

  - [Right-of-way widths](http://data.vancouver.ca/datacatalogue/rightofWayWidths.htm) from the City of Vancouver's [Open Data Catalogue](http://data.vancouver.ca/datacatalogue/)
  - "The street right-of-way widths are the legal, property-line-to-property-line widths of City-owned road. Note this is NOT the physically constructed curb-to-curb distance"

## Hall of shame

### Nashville, Tenn.

  - [Planimetric data on sale for $500](http://www.nashville.gov/Planning-Department/Mapping-and-GIS/Map-and-Data-Sales.aspx). You can see the data in their GIS portal base maps, but attempting to access the inferred ESRI endpoint that would house this information will cause its server to refuse to connect you to it.

### Reykjavik, Iceland

  - [Samgöngulínur í Reykjavík](http://opingogn.is/dataset/samgongur-i-reykjavik/resource/570845e9-c9e9-4606-bdd5-a40c85ef62f3) (Transport lines Reykjavik). Edge lines of streets, paths, pavements, parking and biking in Reykjavik. Download is broken.


