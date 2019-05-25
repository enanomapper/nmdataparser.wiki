The NANoREG templates are developed by JRC with collaboration with [FP7 NANoREG](http://www.nanoreg.eu/) project partners and released under open license at [http://www.rivm.nl/en/About_RIVM/International/International_Projects/Completed/NANoREG/NANoREG_Results_Repository_sub_page_ISA_TAB_nano_templates](http://www.rivm.nl/en/About_RIVM/International/International_Projects/Completed/NANoREG/NANoREG_Results_Repository_sub_page_ISA_TAB_nano_templates).

Within eNanoMapper project (WP3 Database) the templates are analysed, [fields](http://ambit.sourceforge.net/enanomapper/templates/fields/) cleaned and [JSON configuration](https://github.com/enanomapper/nmdataparser/wiki/JSON-configuration) files created. The number of [unique terms](http://ambit.sourceforge.net/enanomapper/templates/fields/) in the templates is over 800.
 
The NANoREG templates are organized as one spreadsheet per assay, multiple NM can be entered as rows. One Excel file may contain more than one assay, measuring the same endpoint.
The metadata is organised in several groups:

#### Sample information. 
Contains information about the NM (including names, ID, supplier, vial number and replicate number, as well as dispersant). The reporting organisation, operator and date of the experiment are also in this section.

#### Unnamed group listing the module, the endpoint, and the assay name 

* module (phys-chem, in-vitro or in-vivo), 

* endpoint (e.g. cell viability)

* assay name (e.g. “Alamar blue”).

#### Method and instrument information

*	A subgroup “size distribution” , providing placeholders for size distribution measured for the sample (including details on the dispersion protocol and dispersion medium). These fields are (almost) constant across all templates.

*	Any parameter describing the experiment, including cell lines, instrument, controls, time points, concentratons. These differ widely across different experiments.

#### Results

*	Several columns to specify measurement outcomes, along with uncertaintly.

#### SOP (reference to the protocol)