DSN Utilities are one of the multi-mission utilities in Aerie's Multi-Mission Utilities suite. Currently, Aerie's DSN utilities can be used to:

* Import data from a Station Allocation (.SAF) File
* Import data from a View Periods (.VP) File 
* Export an Aerie plan to a Station Allocation (.SAF) File
* Export an Aerie plan to a View Period (.VP) File
* Importing external geometric data into an Aerie resource

# Background: Importing and Exporting a .SAF File
The currently supported standards include the legacy text based 0245 SIS for the .SAF. Each line item in the .SAF corresponds to a station allocation. Aerie's DSN Utilities has a Station Allocation activity. When a .SAF is imported into Aerie, a `DSN_Track` activity instance is created for each line item. When a .SAF is exported from Aerie, a new .SAF file is created, where ever line item in the .SAF corresponds to a `DSN_Track` activity instance in the plan.

A .SAF file describes the availability of DSN stations. A .SAF has a header with metadata about a mission and the DSN station. The line-items in a .SAF include the pass type (an enum), the start of the allocation (SOA), the beginning of the track (BOT), the end of the track (EOT), and the end of the activity (EOA). The .SAF alsp has antenna ID. These values are the parameters to a `DSN_Track` activity, which can be found in this repository [here](https://github.com/NASA-AMMOS/multi-mission-utilities-DSN/blob/main/src/main/java/dsn/activities/DSN_Track.java).


# Background: Importing and Exporting a .VP File
The currently supported file format is JPL OPS-6-15. Each line item in the .VP file corresponds to a view period event. Aerie's DSN Utilities has a View Period activity. When a .VP is imported into Aerie, a `DSN_View_Period` activity instance is created for each line item. When a .VP is exported from Aerie, a new .VP file is created, where ever line item in the .VP corresponds to a `DSN_View_Period` activity instance in the plan.

A .VP file describes when a DSN station is in view (the line of sight) of a S/C. The .VP file includes metadata about a mission and the DSN station. The line-items in a .VP include the azimuth, elevation, and round trip light time. These values are the parameters to a `DSN_View_Period` activity, which can be found in this repository [here](https://github.com/NASA-AMMOS/multi-mission-utilities-DSN/blob/main/src/main/java/dsn/activities/DSN_View_Period.java).

# Getting Started with File Import and Export
If you are new to Aerie, get started [by reviewing the documentation in the Aerie repository](https://github.com/NASA-AMMOS/aerie).

Once you have installed Aerie, familiarize yourself with the Firesat mission.

To ingest .VP and .SAF files, follow the instructions in the DSN Utilities [README](https://github.com/NASA-AMMOS/multi-mission-utilities-DSN/tree/71fd4524e01dcc4f8b839017b9bf593658797cf9#readme).
# Importing External Data into Aerie

To import external data into Aerie, first ensure that the external data source is being included in the jar. If using IntelliJ, place your data within the `Resources` folder and update the Project Structure to include the `Resources` directory in the product root:

![image (4)](https://github.com/NASA-AMMOS/multi-mission-utilities-DSN/assets/19382822/18d3e6d3-bc89-40b8-964f-4f7a352095e6)

![Screenshot 2023-07-21 at 2 52 29 PM](https://github.com/NASA-AMMOS/multi-mission-utilities-DSN/assets/19382822/c39c979e-1631-493e-90e8-6fe29c98234f)

In the near future, the approach to reading in files will be updated to be more seamless. Until then, build the jar with the external data files. If you store external data in a different location within the jar, update the related file paths. 

Alternatively, you can replace the data in the DSN Multi-Mission Mode [Resources/data.txt](https://github.com/NASA-AMMOS/multi-mission-utilities-DSN/blob/external-data/src/main/resources/data.json), update any related resources, and build the jar as you normally would.

Once the jar is built, the resources' values can be viewed in the Aerie UI.  Here is an image of the UI displaying the `elevation` and `azimuth` resources.  
<img width="1237" alt="Screenshot 2023-07-25 at 8 43 47 AM" src="https://github.com/NASA-AMMOS/multi-mission-utilities-DSN/assets/19382822/aacc633f-f4df-4092-a302-aea153e8b32b">


