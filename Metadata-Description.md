# Table with all Metadata keys and a short description

|#|Key |Description |Example |
|---|---|---|---|
| 1 | name | File name or database table name | oep_metadata_table_example_v14 |
| 2 | title | Human readable title | Metadata Example Table |
| 3 | id | Uniform Resource Identifier (URI) that unambiguously identifies the resource. This can be a URL on the data set. It can also be a DOI (Digital Object Identifier). | https://example.com |
| 4 | description | A description of the package. It should be usable as summary information for the entire package that is described by the metadata. | Example table used to illustrate the metadata structure and meaning |
| 5 | language | Language used within the described data structures (e.g. titles, descriptions). The language key can be repeated if more languages are used. Standard: IETF (BCP47) | [en-GB, de-DE, fr-FR] |
| 6 | keywords | An Array of string keywords to assist users searching for the package in catalogs. | [example, template, test] |
| 7 | publication date | Date of publishing. Date Format is ISO 8601 (YYYY-MM-DD) | 2019-02-06 |
| 8 | context | Object. Contains name-value-pairs that describe the general setting, evironment or project leading to the creation or maintenance of this dataset. ||
| 8.1 | homepage | URL of Project | https://openenergy-platform.org/ | 
| 8.2 | documentation | URL of the projects source code | https://github.com/OpenEnergyPlatform/examples/wiki/Metadata-Description | 
| 8.3 | sourceCode | URL of Project | https://github.com/OpenEnergyPlatform | 
| 8.4 | contact | Reference to the creator or maintainer of the data set | contact@example.com | 
| 8.5 | grant_no | In a publicly funded Project: the identifying grant number | 01AB2345 | 
| 9 | spatial | Object. Contains name-value-pairs describing the spatial context of the contained data. | |
| 9.1 | location | In the case of data where the location can be described as a point. May come as coordinates, URI or addresses with street, house number and zip code | 52.433509, 13.535855 |
| 9.2 | extent | Covered area. May be the name of a region, or the geometry of a bounding box. | Europe |
| 9.3 | resolution | Pixel size in case of a regular raster image. Reference to administrative level or other spatial division that is present as the smallest spatially distinguished unit size. | 30 m |
| 10 | temporal | Object. Time period covered in the data ||
| 10.1 | referenceDate | In the case of data where the location can be described as a point. May come as coordinates, URI or addresses with street, house number and zip code | 52.433509, 13.535855 |
| 10.2 | start | | Europe |
| 10.3 | end | | |
| 10.4 | resolution | | |