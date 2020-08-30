Effect blocks define several levels of aggregation (data structuring): 
* blocks
* sub-blocks 
* value groups
* parameters (i.e. experimental conditions) associated to the each value  

Effect Blocks are divided into a rectangular grid of sub-blocks. Within each sub-block a set of value groups can be defined.
In a particular sub-block, each element of the VALUE_GROUPS array describes the experimental values for a separate endpoint measurement packed with a set of experimental conditions. Each value from the value group is imported into the data base together with a separate combination of experimental conditions (see figure below).

[[images/jsonconfig/jsonCfgEB01.PNG|alt=JSON configuration of an EFFECT_BLOCK]]

The NMDataParser supports expressions with predefined variables to allow a more flexible definition of the blocks, sub-blocks and value groups. For example, SUBBLOCK_SIZE_ROWS attribute (the vertical size of each sub-block) is equal to 4 + number of concentrations used in the CFE assay. 

The following expression is used: **2 + Concentrations.size() + 2** i.e. count 2 rows above and 2 rows beneath the main group of measurements spanning all concentration values: 0.01, 0.1, 0.3 ,…,75 ug/cm2. 

Hard coding the block and sub-block sizes is always an option (e.g. use directly 13 instead of “=2 + Concentrations.size() + 2”) but expressions usage gives more flexibility and allows reuse of same JSON configuration for parsing multiple Excel files. For instance, CFE experiments with different sets of exposure times, replicates and concentrations will be parsed with the same JSON if expressions are used.

[[images/jsonconfig/jsonCfgEB02.PNG|alt=Sub-block definition]]






