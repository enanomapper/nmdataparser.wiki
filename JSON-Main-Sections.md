

The NMDataParser JSON configuration syntax includes a set of keywords, specifying different strategies for reading the data from one or several excel sheets, as well as allowing combination of the excel structures (sheets, rows, columns, blocks of cells and cells) into the eNanoMapper data model. The JSON configuration file consists of several major sections which are objects on the first level of JSON schema: 

````
"TEMPLATE_INFO": {
		...
},
"DATA_ACCESS": {
	...
},
"SUBSTANCE_RECORD": {
	...
},
"PROTOCOL_APPLICATIONS": [
	...
]
````


### **TEMPLATE_INFO** section 
**TEMPLATE_INFO** is the first section and used for technical (administrative) purposes only. This section contains attributes like: **NAME**, **VERSION** and **TYPE**.

### **DATA_ACCESS** section 

Section **DATA_ACCESS** defines the basic access to the spreadsheet template information i.e. how data for the substance records (nanomaterials) is iterated.
 
### **SUBSTANCE_RECORD** section 
**SUBSTANCE_RECORD** is a section that defines [data locations](JSON-EDL) of the basic fields (components) of a substance record from the data model. 

### **PROTOCOL_APPLICATIONS** section 
The last major section on the first JSON level, **PROTOCOL_APPLICATIONS**, configures how to read an array of ProtocolApplication objects which are included in the SubtsanceRecord object defined in the previous section. 
 **PROTOCOL_APPLICATIONS** in an array of Protocol Application configurations. These Protocol Applications are associated with the Substance Record object, defined in the previous section.

````
{
	"TEMPLATE_INFO" : 
	{
		"NAME" : "NanoReg",		
		"VERSION" : "TEM",
		"TYPE" : 1,
		"ALLOW_QUALIFIER_IN_VALUE_CELL" : 1
	},
	
	"DATA_ACCESS" : 
	{
		"ITERATION" : "ROW_SINGLE",
		"SHEET_INDEX" : 1,
		"START_ROW" : 5,		
		"RECOGNITION" : "BY_INDEX",
		...
	},

	"SUBSTANCE_RECORD":
	{
		"COMPANY_NAME" : 
		{
			"COLUMN_INDEX" : 3,
		},
		
		"OWNER_NAME" : 
		{
			"COLUMN_INDEX" : 4,			
		},		
		
		"SUBSTANCE_TYPE" : 
		{
			"COLUMN_INDEX" : "B"	
		},
		
		"OWNER_UUID" : 
		{
			"COLUMN_INDEX" : 5
		},

		...		
	}
}
````