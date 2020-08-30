Effect blocks define several levels of aggregation (data structuring): 
* blocks
* sub-blocks 
* value groups
* parameters (i.e. experimental conditions) associated to the each value  

Effect Blocks are divided into a rectangular grid of sub-blocks. Within each sub-block a set of value groups can be defined.
In a particular sub-block, each element of the VALUE_GROUPS array describes the experimental values for a separate endpoint measurement packed with a set of experimental conditions. Each value from the value group is imported into the data base together with a separate combination of experimental conditions (see figure below).
[[images/jsonconfig/jsonCfgEB01.PNG|alt=JSON configuration of an EFFECT_BLOCK]]


