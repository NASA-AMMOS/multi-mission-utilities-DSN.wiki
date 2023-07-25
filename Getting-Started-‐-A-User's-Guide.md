DSN Utilities are one of the multi-mission utilities in Aerie's Multi-Mission Utilities suite. Currently, Aerie's DSN utilities can be used to:

* Import data from a Station Allocation (.SAF) File
* Import data from a View Periods (.VP) File 
* Export an Aerie plan to a Station Allocation (.SAF) File
* Export an Aerie plan to a View Period (.VP) File
* Importing external geometric data into an Aerie resource

# Background: Importing and Exporting a .SAF File
The currently supported standards include the legacy text based 0245 SIS for the .SAF. Each line item in the .SAF corresponds to a station allocation. Aerie's DSN Utilities has a Station Allocation activity. When a .SAF is imported into Aerie, a Station Allocation activity instance is created for each line item. 

# Background: Importing and Exporting a .VP File
The currently supported file format is [link]. Each line item in the .VP file corresponds to a view period event. Aerie's DSN Utilities has a View Period activity. When a .VP is imported into Aerie, a View Period activity instance is created for each line item. 

# Getting Started with File Import and Export
If you are new to Aerie, get started [by reviewing the documentation in the Aerie repository](https://github.com/NASA-AMMOS/aerie).

Once you have installed Aerie, familiarize yourself with the Firesat mission.

To ingest .VP and .SAF files, follow the instructions in the DSN Utilities [README](https://github.com/NASA-AMMOS/multi-mission-utilities-DSN/tree/71fd4524e01dcc4f8b839017b9bf593658797cf9#readme).

# Importing External Data into Aerie

