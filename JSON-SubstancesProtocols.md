The SUBSTANCE_RECORD section contains a set of EDLs for reading of the basic fields of a Substance Record as described in the data model. This section includes attributes: SUBSTANCE_NAME, OWNER_NAME, SUBSTANCE_TYPE, OWNER_UUID, SUBSTANCE_UUID, PUBLIC_NAME, EXTERNAL_IDENTIFIERS, COMPOSITION, etc. The figure below illustrates the configuration for reading of NM name and CAS number mapped as an external identifier into the eNanoMapper database. 

[[images/jsonconfig/jsonCfg01.PNG|alt=iteration in mode ROW_SINLGE]]

Most often the PUBLIC_NAME field is used for generation of Substance Record UUID which is the basis for many important data operations within eNanoMapper database.


[**Next: Effect Blocks**](JSON-EffectBlocks)