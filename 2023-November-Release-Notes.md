### 2024 HUD Data Standards
As noted in the September release notes, the warehouse has been updated with the FY 2024 HMIS changes. Please note, not all of the HUD reports have been updated (see below for details), and any report that depends on an outstanding HUD report update will also fail to run correctly. Right now that is limited to the SPM-dependent reports. We’ve added a note to the top of any report that uses a HUD report in the background to indicate that it should not be considered functional at this time. The other non-HUD reports should be functioning with the 2024 updates. Here is our anticipated schedule for when HUD Reports will be available: 
* APR/CAPER - Complete
* CE-APR - Complete
* LSA - Complete
* PATH - Complete
* SPM - December
* PIT/HIC - January

### CAS
* **_Weekly Summary Email_** - New feature in CAS that sends an automated email, to a user, with a list of all currently open matches on which they are a contact. To utilize this feature:
  * Navigate to the Site Configuration page in CAS
  * Add a day of the week to Send match summary email on
  * Each user who would like to receive this weekly summary will need to check the  Receive weekly match summary email option on their Edit Account page. 
* _**Route 10 - PSH Non-Voucher**_
  * Add Decline, Park, Cancel reasons to the last step of the route. 

### Cohort
* _**Cohort Columns**_ - Added description field for each column on the Edit Cohort Column Names page. Descriptions are visible on the Edit Visible Columns tab and as a tooltip on the column header in a cohort. 

<img width="468" alt="Picture1" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/9a6f2146-8c00-472e-88b0-06003f244546">

_Example of Cohort Column Description_

### Community of Origin Report
A new report that includes the geographic location indicating the earliest known source overlapping the report for each client. 
The report can be used to understand:
* The top originating CoCs for clients across the Country.
* The top zip codes of origin for clients. 
* Migration patterns from an originating location to a current location. 
* Completeness of Community of Origin data.

Geographic Information comes from:
* Custom import of data (as built and agreed upon with Green River)
* Last Permanent Zip Code (retired in 2024 Standards)

Documentation - Published information related to the Community of Origin Report including Description, Universe, Results, Revision History, Calculation Notes, and FAQs. [Documentation is available here](https://github.com/greenriver/hmis-warehouse/wiki/Community-of-Origin).

### Data Sources
* _**Importer Extension**_
  * _**Set Prioritization Status to “Placed on prioritization list”**_ - New importer extension that sets the Prioritization Status on all CE Assessments to Placed on Prioritization List. 

### Population Dashboards
* _**Documentation**_ - Published information related to the Population Dashboards including Description, Universe, Results, Revision History, Calculation Notes, and FAQs. [Documentation is available here](https://github.com/greenriver/hmis-warehouse/wiki/Population-Dashboards).

### System Pathways Report
* _**Documentation**_ - Published information related to the System Pathways Report including Description, Universe, Results, Revision History, Calculation Notes, and FAQs. [Documentation is available here](https://github.com/greenriver/hmis-warehouse/wiki/System-Pathways-Report).

### Universe Selection
* _**Documentation**_ - Published information related to the Universe Selection options for reports. [Documentation is available here](https://github.com/greenriver/hmis-warehouse/wiki/Report-Guide).

### Bug Fixes, Minor Updates, and Client-Specific Changes
* _**Boston Pathways/Transfer Assessment**_ - Added checkbox to certify self-reported days homeless. 
* _**Cohorts**_
  * Fixed client search error on cohorts. 
  * Fixed issue causing the Excel Download to not populate correctly.  
* _**Route 9 - PSH Voucher**_
  * Updated prioritization to include Length of Time Homeless tie-breaker. 
* _**Route 10 - PSH Non-Voucher**_
  * Updated prioritization to include Length of Time Homeless tie-breaker.
* _**State-Level Homelessness Report**_ - Fixed bug causing report to fail.
* _**TalentLMS**_ - Fixed configuration and display for the City of Boston.