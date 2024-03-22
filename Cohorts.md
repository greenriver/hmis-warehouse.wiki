### Revision History
**11/2023**
- _**Cohort Columns**_ - Added description field for each column on the Edit Cohort Column Names page. Descriptions are visible on the Edit Visible Columns tab and as a tooltip on the column header in a cohort. 
  <img width="470" alt="1" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/2ba3c752-f3e4-4671-aba2-bc02b0c27510">

  _Example of Cohort Column Description_

**7/2023**
- _**Cohort Columns**_
  - _**Client Note**_ - Exposed date of note. 
  - _**Sorting**_ - Fixed bug causing sorting issue. Note - Sorting only works with the down arrow with some browsers. 
- _**Matched Tab**_ - Updated logic in tab
  * Cohort Client must be "active"
  * Cohort Client must have a value in "Referral Program Youth"
  * Cohort Client must have a value in "Match Date"

**6/2023**
* _**Cohort Search -**_ Expanded search option on cohort to include search by Client ID. The results will display the list of cohorts which include the client.
* _**Tabs -**_ Cohorts can now have multiple, custom tabs that populate from data-driven calculations. (Custom tabs and calculations are added directly to the database currently, but tabs can be generated based on values from most cohort columns.)
* _**Cohort Tab Header -**_ Added number of clients next to each tab header (Active Clients, Housed, Ineligible, Inactive, Removed).
  
   <img width="444" alt="1" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/475a6e6b-6b98-4b22-9412-14fcd6286079">

   _Image of updated cohort tabs_

* _**Cohort Details -**_ Exposed Required Permission and SQL Query on Edit screen.
 
  <img width="470" alt="2" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/24e67800-432f-4dd9-b570-64b8c84575d8">

   _Image of Required Permission SQL Query Table_

* _**Columns -**_ Added a new column “Transfer V3 Assessment Date” which is the date a client received a Transfer assessment (City of Boston, MA). 
* _**Add Clients -**_ Fixed issue causing slow response when adding clients active within a date range. 
* **Client Dashboard -** Updated the list of cohorts on a client profile to include cohorts where the client is inactive. The display now includes Active and Recent Homeless Activity columns.
 
  <img width="358" alt="3" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/5f459326-a667-4253-912e-748e016e2ec1">

  _Image of cohort table on Client Dashboard_

**5/2023**
* _**Cohort Columns**_
  * _**Last Intentional Contact**_ - Updated cohort column to list projects in reverse chronological order and include confidential projects without their name.

**4/2023**
* _**Cohort Columns**_
  * _**Current Living Situation**_ - Added a new cohort column that shows the most recent current living situation.
  * _**Number of Days Homeless (Pathways)**_ - Added a new cohort column that shows the days from the Pathways or Transfer assessment. If the client does not have a Pathways assessment, the field will be blank. 

**3/2023**
* _**Enforce Project Visibility in Cohorts **_- A new option on cohorts that limits the details a user can see to just those projects to which they are assigned.
* _**Cohort Columns**_
  * _**Last Intentional Contact**_  - New cohort column that includes  HUD Service, CE Events, Currently Living Situations, and Custom Services if available.

**2/2023**

* _**Cohort Permissions**_ - New cohort permissions have been added to the warehouse to distinguish specific cohort functions and access. These permissions are assigned by role and include:
  * _**Can configure cohorts**_ - Ability to create, configure, and remove cohorts
  * _**Can add cohort clients**_ - Ability to add, remove, and import cohort clients
  * _**Can manage cohort data**_ - Ability to modify all visible cohort client data (except for 'Active')
  * _**Can view cohorts**_ - Ability to view, but not modify, cohorts
  * _**Can participate in cohorts**_ - Ability to modify editable visible cohort client data
  * _**Can view inactive cohort clients**_ - Ability to view inactive cohort clients
  * _**Can manage inactive cohort clients**_ - Ability to update if client cohorts are active (grants the ability to see inactive clients)
  * _**Can download cohorts**_ - Ability to download the contents of a cohort
  * _**Can view deleted cohort clients**_ - Ability to view the clients removed from a cohort
  * _**Can view cohort client changes report**_ - Ability to view the history of clients added and removed from a cohort

_**1/2023**_
  * _**Cohort based on Project Group**_ - Added a new function that allows cohorts to be based on a project group. The cohort includes clients with an open enrollment at a project contained in the group. Clients cannot be added or removed manually.  To use this function, navigate to the Edit tab on the cohort and select a project group under Automation.
  * _**Cohort Columns**_
    * _**Client Notes**_ - Added ability to send a notification from Client Notes.


### FAQs