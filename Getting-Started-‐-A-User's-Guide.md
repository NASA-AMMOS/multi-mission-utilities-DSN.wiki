DSN Utilities are one of the multi-mission utilities in Aerie's Multi-Mission Utilities suite. Currently, Aerie's DSN utilities can be used to:

* Ingest data from a Station Allocation (.SAF) File
* Ingest data from a View Periods (.VP) File 
* Export an Aerie plan to a Station Allocation (.SAF) File
* Export an Aerie plan to a View Period (.VP) File
* Ingesting external geometric data into an Aerie resource

# Ingesting a .SAF File
The currently supported standards include the legacy text based 0245 SIS for the .SAF. Each line item in the .SAF corresponds to a station allocation. Aerie' DSN Utilities has a Station Allocation activity. When a .SAF is ingested into Aerie, a Station Allocation activity instance is created for each line item. 

If you are new to Aerie, get started [by reviewing the documentation in the Aerie repository](https://github.com/NASA-AMMOS/aerie).