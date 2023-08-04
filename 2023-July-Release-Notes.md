### Cohort Updates
* _**Columns**_ 
  * _**Client Note:**_ Exposed date of note. 
  * _**Sorting:**_ Fixed bug causing sorting issue. Note - Sorting only works with the down arrow with some browsers. 
* _**Matched Tab:**_ Updated logic in tab
   1. Cohort Client must be "active"
   2. Cohort Client must have a value in "Referral Program Youth"
   3. Cohort Client must have a value in "Match Date"

### CoC Performance Measurement Report
* _**Charts**_ - Fixed a bug causing charts to look distorted. 
* _**Filter**_
  * _**Comparison Pattern**_ - Added a new filter to review results by Prior Period or Prior Fiscal Year. Prior Period includes the same timeframe for the year prior. Prior Federal Fiscal Year includes the last Fiscal Year (10/1 to 9/30). 

### Date Homelessness Started Report 
* _**Filter**_
  * _**Dates to Compare**_ - Added a new filter to review results by Entry to Exit, Date Homelessness Started to Entry, or Date Homelessness Started to Exit.
* _**Download**_ - Fixed bug causing Excel download to fail.

### HMIS Data Quality Tool
* _**Download**_ - Added Excel download option for By Client tab. 

### System Pathways Report 
* _**Access**_ - Limited access to drilldowns to users with “Can view clients” or “Can edit clients” permissions.
* _**Universe Selection**_ - Added Coordinated Entry to the Project Type filter criteria.
* _**Download**_ - Added “Download Report” button that downloads a PDF of the Sankey Chart and associated table result by project type. 
* _**Live-Filter**_ 
  * _**CE Involved**_ - Added new filter for clients With CE Assessment
  <img width="470" alt="Release notes 1" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/f0ed57a0-db2d-4241-89a7-ba423debb980">
* _**Sankey Chart**_ - Added a description to explain who is included in each node.
  <img width="427" alt="Release notes 2" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/19579fa1-dafd-4649-bf26-a45f9a51d2b4">
* _**Results Table**_ - Added hyperlinks to the count column.
* _**Bar Charts**_ 
  * _**Added a dotted line between rows in each chart.
  * _**Removed rows from the charts where results are zero.
<img width="427" alt="Release notes 3" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/3adf6c74-a39b-43d0-ab55-84a8a1c9f585">
* _**Demographic Breakdown**_  - Updated dropdown so that a selection updates both “Clients by” and “Average Days by” results. 

### CAS Updates 
* _**DEHV Navigation Route (Match Route 8)**_
  * _**Reordered step 4 and 5
  * _**Removed decline and cancel/park reasons.
* _**DEHV Case Management Route (Match Route 9)**_
Removed decline and cancel/park reasons.

### Bug Fixes, Minor Updates, and Client-Specific Changes
* _**HAP Report**_ - New report that calculates the number of households with children, adult-only households, unduplicated adults and unduplicated adults and children that received bridge housing, case management, rental assistance, emergency shelter, or innovative supportive housing. The eRAP Data CSV must be uploaded to queue the report.
