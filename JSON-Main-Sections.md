Main sections

TEMPLATE_INFO section
Defines basic info for the data format being imported. Intended mainly for internal usage. This section contains the options: NAME, VERSION and TYPE.

DATA_ACCESS section
defines the basic access to the excel file

PARALLEL_SHEETS section
is used to set up simultaneous access to several sheets of a given excel file.

SUBSTANCE_RECORD section
Defines the reading (data locations) of the basic fields of a substance record.

PROTOCOL_APPLICATIONS section
Defines how to read an array of ProtocolApplication objects which are included in the SubtsanceRecord object defined in the previous section.
