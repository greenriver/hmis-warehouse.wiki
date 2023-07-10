### Scorecard Updates 
* _**% of clients who increased income through employment**_: Combined Leavers and Stayers into a single metric.
* **_% of clients who increased non-earned income_**:  Combined Leavers and Stayers into a single metric. 
* _**Type of housing project proposal; RRH, PSH, Joint TH-RRH**_: Moved to top of section “Alignment with CoC/HUD Policy Priorities”.
* _**Invoicing- submit invoices- on time, with all back up materials, and for eligible activities**_: Divided metric into "Invoice Timeliness" and "Invoice Accuracy"
  * Added Scoring for Invoice Timeliness
    * 3 pts: Invoices regularly submitted on time
    * 2 pts: Invoices submitted usually on time
    * 1 pt: Invoices submitted quarterly or less frequently than monthly
  * Added Scoring for Invoice Accuracy
    * 3 pts: Invoices regularly complete and accurate
    * 2 pts: Invoices occasionally contain a few errors
    * 1 pt: Invoices frequently contain errors that require correction
* _**Project utilization rate from current project operating year:**_ Moved to the last question in the “Project Performance” section.
* _**Time to Lease Up; Average days from project enrollment date to move-in date**_: Added  "0pts: Over 180 days, or less than 1 day" to Time to Lease Up.
* _**Project Returns**_: Updated points:
  * 6 points 0 - 5%
  * 3 points > 5 - 10%
  * 0 points > 10%
* _**Project Score**_:
  * _**Project Performance**_: Added 6 Points from Project Utilization.
  * **_Project Financial Performance_**: Removed 6 points from Type of Housing and 6 points from project utilization. 
  * _**Alignment with CoC/HUD**_: Added 6 points from Type of Housing. 

### CAS Updates
* _**HAT Assessment**_: Fixed auto-population of question A6.
* _**Chronic Status**_: Allow option for client's chronic status to be determined from start of CE enrollment. 
* _**Site Configuration**_: Added Site Configuration “Date after which a self-report certification is required”, which only displays if Boston Pathways is selected under “Which method should be used to set CAS values”. Any date after the selected date will trigger the requirement. If the set date has passed and no certification has been uploaded, additional days homeless are capped at 548. The lookback for certification is limited to one year from the current date.
   
  <img width="292" alt="Picture1" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/9252df9f-2f33-495b-9091-798658a00829">

  _Image of new site configuration_

### CoC Performance Measurement Dashboard Updates
* _**Configurator**_:
  * _**Active Checkmark**_ -  Added function to mark a set of goals as active. Only one goal is Active per CoC. Others will default to inactive. 
  * _**Label**_ - Added a field to include a label to a set of goals at a CoC. If a label is not added, it will default to the CoC name.
  * New report runs will keep goals that were active at the time of the run.
* _**Brief - Length of Time Homeless**_: Separated goals for the Length of Time Homeless measures ES, SH, and TH and Length of Time Homeless in ES, SH, TH, and PH.
* _**Non-Recurring - Destination**_: Separated goals for each Destination breakdown SO; ES, SH, TH, RRH, PH; and  RRH or PH. 
* _**Non-Recurring - Return to Homelessness**_: 
  * Added 12 Month Return to Homelessness.
  * Separated goals for the 12 Month return to homelessness.

### Cohort Updates 
* _**Cohort Search**_: Expanded search option on cohort to include search by Client ID. The results will display the list of cohorts which include the client.
* _**Tabs**_: Cohorts can now have multiple, custom tabs that populate from data-driven calculations. (Custom tabs and calculations are added directly to the database currently, but tabs can be generated based on values from most cohort columns.)
* _**Cohort Tab Header**_: Added number of clients next to each tab header (Active Clients, Housed, Ineligible, Inactive, Removed).

  <img width="292" alt="Picture1" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/349ae04b-4c5a-4412-97ba-1a0a8f68744b">
  
  _Image of updated cohort tabs_

* _**Cohort Details**_: Exposed Required Permission and SQL Query on Edit screen.
  <img width="470" alt="Picture3" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/369ea196-8a3e-401a-83a6-2a0b809fca47">
  
  _Image of Required Permission SQL Query Table_

* _**Columns**_: Added a new column “Transfer V3 Assessment Date” which is the date a client received a Transfer assessment. 
* _**Add Clients**_: Fixed issue causing slow response when adding clients active within a date range. 
* _**Client Dashboard**_: Updated the list of cohorts on a client profile to include cohorts where the client is inactive. The display now includes Active and Recent Homeless Activity columns.

  <img width="298" alt="Picture4" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/160be3c2-9e1b-4b00-83ac-f8072aedef35">
  
  _Image of Required Permission SQL Query Table_

### Demographic Summary Report 
A new report that includes summary data for client demographics with general outcome and recidivism. Results include:
* Adults Gender
* Children Gender
* Age Breakdowns
* Gender Breakdowns
* Gender Age Breakdowns
* Race Breakdowns
* Household Types
* Chronic at Entry
* High Acuity
* Unsheltered and Active in Street Outreach
* Newly Entering Homelessness
* Outcomes

### HMIS Data Quality Tool Updates
* _**Universe Selection**_: Fixed limited visibility of CoC selection on picker.
* _**Results**_: Removed closed projects from the report that have no open enrollments and no open inventory.
* _**Download**_: Added PDF and XLSX download option.


