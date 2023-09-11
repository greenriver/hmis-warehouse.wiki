### Activity Entry Detail Report 
* _**Universe Selection**_ 
  * Fixed bug causing 0 records to return when universe is limited to specific project(s). 
  * Updated Universe Selection to require a Project Type to run. 

### Boston Scorecard Updates 
* _**Project Financial Performance**_ - Updated question **Is the project efficient with funds?** Score Criteria, Weight, and Source Value for FY 2023.
* _**Project Performance**_ - Added question **% of "No Concern" the project received as a result of the most recent program monitoring evaluation**, including new Criteria Source and Point Scale.

### Client Activity Report
A new report that details a client’s recent interactions with projects in the Warehouse. This report can be used to track:
* Where and when a client was last seen.
* A client’s recent activity.

_**Documentation**_ - Published information related to the Client Activity Report including Description, Universe, Results, Revision History, and Calculation Notes. [Documentation is available here](https://github.com/greenriver/hmis-warehouse/wiki/Client-Activity-Report).

### Client Document Report
A new report that details if a client has documents of a specific type, or in a set of document types. This report can be used to track:
* If a group of clients have or are missing required or optional documents.
* If a group of clients have or are missing documents that are current.

_**Documentation**_ - Published information related to the Client Activity Report including Description, Universe, Results, Revision History, and Calculation Notes. [Documentation is available here](https://github.com/greenriver/hmis-warehouse/wiki/Client-Documents-Report).

### CoC Performance Measurement Report
* _**Charts**_- Fixed bug causing overlap in year results in charts.

### Core Demographic
* _**Download**_- Added Personal ID to Client Download.
* _**Disability**_ - Added client details to the disability table. 
* _**Universe Selection**_ - Fixed issue causing an undercount when Chronic selected in universe.

### Demographic Summary Report Updates
* _**Documentation**_ - Published information related to the Demographic Summary Report including Description, Universe, Results, Revision History, Calculation Notes, and FAQs. [Documentation is available here](https://github.com/greenriver/hmis-warehouse/wiki/Demographic-Summary-Report).
* _**Universe Selection**_ - Added a toggle to the Universe Selection called **Mask Small Populations**. Checkmarking this option removes client detail links from the results and download. Bucketing applied:
  * 0- Stays 0
  * 1 to 24 - Sets to 25
  * 25 to 49 - Sets to 50
  * 50 to 99 - Sets to 100
  * 100+ - Rounds up to next multiple of 10 (ex. if 378 shows 380)
* _**Average Length of Stay in Homeless System**_- Fixed bug causing high results. 
* _**Returns to Homelessness after < 1 year**_ - Fixed bug causing low results. 

### HUD Reports - APR
* _**Age of Youth Total (Q27A B6) and Number of youth under 25 (Q5A B13)**_ - Fixed bug causing discrepancy between these two fields. 

### Project Type Performance Report
* _**Returns to Homelessness**_- Fixed bug causing a low count of returns for Rapid Rehousing projects. 

### Service History Calendar  
Redesigned the Service History Calendar:
* _**Filter**_ - Added filter by Project Type, Project and Contact Type
* _**Service History Key and Icons**_- Added key and icons to include Bed Night, Current Living Situation, Extrapolated, Custom, Service, Move-in Date, and CE Event.
* _**View**_ - Updated calendar to month view with the default view set to the month with the most recent service. 
* _**Navigation**_ - Added option to navigate between months, first interaction, and to today’s date. 
* _**Service Details**_ - Added tooltip to services on the calendar that includes details such as project name, entry date, exit date, current living situation number and date, etc. 

<img width="470" alt="Picture1" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/35bbe406-51d6-4414-a56e-a1f37fa41d70">

_Example of updated Service History Calendar_


### Bug Fixes, Minor Updates, and Client-Specific Changes
* Fixed bug causing a user’s original deactivation date to be displayed instead of the most recent on the inactive users page.  
* _**State-Level Homelessness Report Generator Households**_ - Updated calculation from counting unique household IDs to counting unique heads of households.
* _**System Pathways Report Filter**_ - Fixed bug causing filter for Household Type to not function. 
