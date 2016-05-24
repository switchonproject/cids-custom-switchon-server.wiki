Processing Instructions allow the SIP Backend to perform certain tasks when meta-data is uploaded to SIP Meta-Data Repository. Processing Instructions are provided as part of the meta-data (property *uploadmessage* of the *repesentation* entity) submitted via the SIP REST API to SIP Meta-Data Repository, e.g. by clients like the [SIP HTML Open Data Registration Tool](https://github.com/switchonproject/sip-html5-resource-registration). For more information on the structure of meta-data entities refer to the specification SWITCH-ON's [Standard Information Model for Meta-Data](https://switchonproject.github.io/cids-custom-switchon-server/assets/D2_6_FINAL_270614.pdf).

The the SIP Backend supports currently Processing Instructions for the following tasks:

#### Update Spatial Index
The spatial index (table `geom_search`) of the Meta-Data Repository that enables geographic searches for resources can both be populated by 
- a) the actual spatial coverage of the resource provided as part of the property *spatialcoverage* (table `geom`) of the resource meta-data (commonly a bounding box)
- b) geometries (points, multipoints, polygons or multipolygons) available in a representation (the actual data) of a resource (commonly an ESRI Shapefile).

a) is the default behaviour, if no dedicated processing instruction is provided. Thus, to instruct the SIP Backend to update the spatial index with the contents of a spatial data file (e.g. ESRI Shapefile),  the property *uploadmessage* of the actual *representation* entity (the representation of the actual spatial data file) has to be provided according to the following specification.

The Spatial Index of the Meta-Data Repository can currently automatically be updated with the contents of ESHRI Shape File **archives**. That is a ZIP file that has to contain the .SHP file along with the required .SHX, .DBF, etc. files. This leads to the following requirements regarding the properties of the representation entity holding the Processing Instruction:


https://github.com/switchonproject/cids-custom-switchon-server/issues/46#issuecomment-121520713
