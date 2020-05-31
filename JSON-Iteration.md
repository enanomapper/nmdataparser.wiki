DATA_ACCESS section defines the basic parameters for data access and iteration of the NM substances. The EDLs set iteration the mode through attribute ITERATION. 
NMDataParser supports several modes of iteration summarized in the following table: 

|Iteration mode  |Description  |
|:-------------|-------------|
|ROW_SINGLE|Data is accessed treating each excel table row as a separate  Substance record|
|ROW_MULTI_FIXED | A fixed number of rows are treated as a separate Substance record|
|ROW_MULTI_DYNAMIC|A dynamic number of rows are used to load a Substance record (the number of rows may vary for each record)|
|ABSOLUTE_LOCATION|The data component is read from an absolute location within the excel file (sheet, row and column must be defined)|
|JSON_VALUE|Data component is taken directly from the JSON configuration file|
|VARIABLE|Data component is taken directly from the list of variables loaded|
|SUBSTANCE_RECORD_MAP|Substance record list is defined via a mechanism using variables. This mode is used for mapping complicated effect blocks to a predefined lists of substances|

