# Future Suggestions for Aerie User Centric Software Design
The current approach to computing geometry-based values, like elevation, azimuth, or view periods, requires the user to design and develop their own configuration management system. The examples here can be thought of as a starting point for new users. However, as Aerie continues to mature multi-mission-utilities, an Aerie available configuration management system will be provided. This is the suggested blueprint for the process that a user should take from start to finish. This process minimizes additional configuration work a user has to do. 

The user represents a mission planner, who is interested in working on mission planning with Aerie as soon as possible. This user wants to minimize the amount they work on the software outside of mission plan specifics. This use case is meant to minimize the amount of software-specific work a user has to do to begin planning.

(Note this process does not exist yet, but is a suggestion for the future.)

0. User searches the internet for Aerie. The first link they see should be the landing page. 
1. The landing page prompts the user to enter information about a mission they are interested in. (e.g. a UI for a lander mission, deep-space, etc.)
2. User clicks on the link the landing page generates for them. This link takes them to a publicly deployed version of the Aerie UI with a pre-built plan and view that meets the needs they specified in Step 1. 
3. User evaluates the tool and modifies the plan and view to meet their needs. User can modify plan using configuration tools. User uses Aerie documentation to help them with this step. 
4. User can click a prompt for deploying locally which routes them to the Quick Start guide to deployment. 

At this point, the user can proceed in a few ways:

A. Build constraints and scheduling rules using existing Jar
B. Clone related repo, build specific Jar
C. Clone related repo, customize model (e.g. change activities, add resources, etc.), re-build specific Jar

Features
* Set of read-only plans, constraints, scheduling rules
* Ability to clone/branch/copy one of the plans so it can be modified 
* Guided documentation embedded in iFrame (useful for new users e.g. dragging activities requires holding down shift key). This will be an added benefit considering the existing Aerie quick start videos available. 
* We considered shared instances and letting users upload new jars on new instances. We can also provide a docker-compose yaml for easy local deployment, but we need to provide documentation on how users can stand up their own server to leverage sharing capabilities. 
* Consider providing capability to modify/create constraints and scheduling rules in UI (Step 3).
* Have the ADT be connected to the shared Aerie UI instance so that users can edit activities 
* Model Configuration -> 2 flavors, 1. simulation configuration (e.g. spice kernels user wants) and 2. model based configuration (e.g. related to activities, what antennas you want, what objects you want to compute geometry for, etc.)
* Would be nice for user to be able to browse local file system and select files, like kernels, that users want in the Aerie UI (step 3). Could have custom kernel as baseline for UI. 
* Configure what resources get computed (empty resources?) as a performance optimization - maybe used the Aerie equivalent to arrayed resources
* Move Jar packages from GitHub to Maven 


 This is an Aerie deployment provided and managed by Aerie. User may be able to even deploy their own instance with this tool. Aerie will have different missions represented. 
1. The user will deploy Aerie, and familiarize themselves with the basics of Aerie using a premade jar provided by Aerie. A user will pick the jar that is closest in domain to their project, or pick a "bare-bones" one if they are just getting started. 
   * There will be many flavors of jars to choose from (firesat + lunar, firesat + deep space, etc.)
2. The user will become familiar with building the jar they chose.
3. Actual configuration step for mission specific values? This step will help the user go from using the existing mission model to creating your own.

***

3. The user will use an approach, like Spring Boot, to select all the "plugins" they need to get started (e.g. DSN, power, etc.) There will be different configurations/versions a user can leverage (e.g. firesat, lunar, deep space, etc.)
   * The configuration will effectively manage importing the necessary libraries (like the DSN utilities)
  
   The user will open an Aerie Configuration Management tool, where they can specify the following things:
   * The NAIF and DSN ID of their spacecraft 
   * The time delta between Spice computations
   * Their plan ID
   * The DSSs they want to compute geometric values for
   * The geometric values they want to represent as resources that get created dynamically (without prior need to specify the resource name, register the resource, etc.)
   * If they want to use the default Kernel set, or use their own kernel set
   * The file paths they want computed data stored (if not using the default)
   * The Spice function parameters they want to use (e.g. light time correction, step size, etc.) if not using the default
   * The computations they want to do for each DSS (azimuth, elevation, view period, etc.)
   * If they want to re-compute data or use existing data on file
   * If log outputs should be printed or not
   * An option to automate any combination of steps 8-10 below by executing one command (as opposed to one command per step). 
4. The user will build the jar 
5. The user will create a plan in the Aerie UI and upload their jar
6. The user can execute a command that will do the following:
   1. Use the plan ID to determine the start and end time of the plan
   2. Compute geometric resource data (if not using previously computed data) for the duration of that plan
7. The user can use the Aerie UI to load the computed geometric resource data
8. The user can execute a command that will do the following:
   1. Use the plan ID to determine the start and end time of the plan
   2. Compute view period windows and create associated view period activities and post these to Aerie plan being viewed in the UI
9. The user can execute a command that will do the following:
   1. Use the plan ID to determine the start and end time of the plan
   2. Parse data from a View Period and/or SAF file, create associated activities, and post these to the Aerie plan being viewed in the UI
10. The user can execute a command that will do the following:
   1. Export View Period and Station Allocation File activities to a .VP or .SAF file. 
11. The user will now be able to see view period activities, station allocation activities, and geometric resources in their plan. 
12. The user can simulate the plan.

# Software Architecture Diagrams
These diagrams were made using the [C4 model](https://c4model.com/). As we update the software, we will also provide new diagrams. The System Context diagram provides a high-level view of the Aerie software system. The Container diagram focuses on the suite of software tools being developed in the Aerie Multi-Mission Utilities. The Component diagram focuses on DSN Multi-Mission Utilities system design. Lastly, the UML includes the fingerprint of the `DSN_Track` and `DSN_View_Period` activities. 
***

<img width="800" alt="Screenshot 2023-07-25 at 10 40 13 AM" src="https://github.com/NASA-AMMOS/multi-mission-utilities-DSN/assets/19382822/69e30528-6e36-46b2-a8d8-5f827f898c0c">

***

<img width="800" alt="Screenshot 2023-07-25 at 10 39 25 AM" src="https://github.com/NASA-AMMOS/multi-mission-utilities-DSN/assets/19382822/8de0287c-e616-40e3-a45c-50dd793315e8">

***
 
<img width="800" alt="Screenshot 2023-07-25 at 10 39 42 AM" src="https://github.com/NASA-AMMOS/multi-mission-utilities-DSN/assets/19382822/e8f3456f-7501-454c-b8cb-d32d8183138f">


***

<img width="800" alt="Screenshot 2023-07-25 at 10 40 29 AM" src="https://github.com/NASA-AMMOS/multi-mission-utilities-DSN/assets/19382822/f6dfd52c-1f30-4374-ad67-22130bd44e4b">
