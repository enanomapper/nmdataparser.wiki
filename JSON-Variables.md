
The VARIABLES key is an additional JSON array attribute within section DATA_ACCESS which is a dynamic list of EDLs for all variables needed in the Excel reading/iteration process. 
The variables are used for constructing the expressions in the Effect Block configuration (as it is shown in next wiki section) and secondly. Also variables can be used for more complex routing of data e.g. the same value can be used in several components of the Substance Record but changed on a single place when JSON configuration updates are needed. 


Variable mappings (attribute VARIABLE_MAPPINGS) facilitate even more complex operations of the data import process. Example of variable mapping usage is given in Figure 11. It is quite common in the IOM-nanoEHS templates that the exposure times within effects blocks to be designated as T1, T2, …, etc. while within the eNanoMapper database the real values should be imported. This is a typical case where variable mapping is applied in the JSON configuration.