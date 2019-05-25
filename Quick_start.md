### Command line application

Reads supported data formats (e.g. Excel + JSON configuration) and writes eNanoMapper RDF or ISA-JSON or JSON format.

* Download [enmconvertor-version.jar](https://nexus.ideaconsult.net/#nexus-search;gav~~enmconvertor~~jar~)

* [More details](https://github.com/enanomapper/nmdataparser/wiki/Convert_Excel_files_to_ISA-JSON_or_RDF) 

* [JSON configuration keywords](https://github.com/enanomapper/nmdataparser/wiki/JSON-configuration)

### Data entry templates (NEW!)

[Nanomaterial characterisation and bioassay templates (based on NANoREG/JRC templates)](http://ambit.sourceforge.net/enanomapper/templates) 

### For developers

````
<dependency>
  <groupId>net.enanomapper</groupId>
  <artifactId>nmparser</artifactId>
  <version>1.3.0-SNAPSHOT</version>
</dependency>
````
Stable release [![DOI](https://zenodo.org/badge/2503/enanomapper/nmdataparser.svg)](https://zenodo.org/badge/latestdoi/2503/enanomapper/nmdataparser)
````
<dependency>
  <groupId>net.enanomapper</groupId>
  <artifactId>nmparser</artifactId>
  <version>1.1.0</version>
</dependency>
````

Development [snapshot at Maven repository](https://nexus.ideaconsult.net/#nexus-search;gav~~enmexcelparser~~jar~)
````
<dependency>
  <groupId>net.enanomapper</groupId>
  <artifactId>enmexcelparser</artifactId>
  <version>1.3.0-SNAPSHOT</version>
</dependency>
````
##### Examples:
- [JSON configuration](https://github.com/enanomapper/nmdataparser/blob/master/src/test/resources/net/enanomapper/parser/csv/ProteinCoronaTest1.json)
- [Excel file](https://github.com/enanomapper/nmdataparser/blob/master/src/test/resources/net/enanomapper/parser/csv/ProteinCoronaTest1.xlsx)
- [More examples](https://github.com/enanomapper/nmdataparser/tree/master/enmexcelparser/src/test/resources/net/enanomapper/parser/csv)