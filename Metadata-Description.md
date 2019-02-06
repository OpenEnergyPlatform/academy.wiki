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
| 8.1 | homepage | URL of Project | https://example.com | 
| 8.2 | documentation | URL of a documentation | https://example.com | 
| 8.3 | source_code | URL of Project | https://example.com | 
| 8.4 | contact | URL of Project | https://example.com | 
| 8.5 | grant_no | URL of Project | https://example.com | 
