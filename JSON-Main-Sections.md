The JSON config file consists of several major sections (objects on the first level of the JSON schema):

### **TEMPLATE_INFO** section 
Defines basic info for the data format being imported. Intended mainly for internal usage. This section contains the options: **NAME**, **VERSION** and **TYPE**.

### **DATA_ACCESS** section 
defines the basic access to the excel file
 
### **SUBSTANCE_RECORD** section 
Defines the reading (data locations) of the basic fields of a substance record. 

### **PROTOCOL_APPLICATIONS** section 
Defines how to read an array of ProtocolApplication objects which are included in the SubtsanceRecord object defined in the previous section.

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