
Most of the attributes in a JSON configuration are based on the concept of Excel Data Location (EDL). EDL is a small JSON section (object) that specifies particular location in the excel workbook. EDL is like an excel internal “coordinates” which say where and how to extract particular piece of information.

[[images/jsonconfig/jsonCfg-EDL.png|alt=eNanoMapper/Ambit data model]]

All major sections of the JSON parser configuration define attributes for particular components of the eNanoMapper/Ambit data model in the form:
````
<Data model entity (JSON attribute name)> : <Excel Data Location>
````
NMDataParser JSON attribute names are identical or resemble the eNanoMapper/Ambit data model components naming (i.e. names used in the SQL database schema or Java library classes). EDL information depends on the iteration mode defined by attribute ITERATION. 


Also short syntax is allowed and encouraged for clear and concise JSON configurations by omitting attributes which are defined globally by DATA_ACCESS section (described below). For example, in iteration mode ROW_SINGLE, only column index is needed (actually the row is not known in advance, it is obtained dynamically on excel rows iteration) while in mode ABSOLUTE_LOCATION column index and row indices are required. In this case excel sheet index is not specified since it is taken globally (by default) from DATA_ACCESS section as well. The above figure illustrates also another commonly used iteration mode called JSON_VALUE i.e. the value for the data model entity (in this example a unit) is given directly in the JSON configuration files. These are most widely used modes of iteration. EDL configuration syntax contains many more flexible options discussed further in the following sections.  

Excel data location may define an array of excel cells. For this purpose, Boolean JSON attribute IS_ARRAY is set to true (if missing, default value is false). Accordingly, fields: ROW_INDICES and COLUMN_INDICES are used to define arrays of row and column indices. Since all row/column indices are given explicitly it is not needed to be consequent numbers hence more complex sets of excel cells are gathered in the array in this way. 
Column indices can be set in two ways: as integers (i.e. indices as number) or as column labels (as used in the Excel standard cell addressing). For example: "COLUMN_INDICES" : [2,3,4] or "COLUMN_INDICES" : ["B","C","D"] are both valid specifications. Also for continues and large sets of indies, an alternative string based syntax is also allowed e.g. "COLUMN_INDICES" : "2-40".

EDL attribute SOURCE_COMBINATION may be set true to define a piece of information obtained as a combination of data from different columns and rows. All data sources are concatenated into a single text value. If needed attribute COMBINATION_SEPARATOR may be used to set a separator string for the source combination concatenation.
