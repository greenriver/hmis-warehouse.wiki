## Project Description
The project data quality report serves as a comprehensive view of how an HMIS project or project group meets various data quality goals as set forth in the [Boston Data Quality Standards and Improvement Plan](https://docs.google.com/document/d/1ytdOmOuvFMO_-wTrVwMs77uusEbBIFOD1eMM3ClWLUU/edit) 

## Value Added
The project data quality report acts as a tool that the CoC and HMIS Lead Agency can use to communicate to providers how they are contributing to the overall data quality of the HMIS System. This report can be used for HMIS data quality monitoring, CoC project monitoring, and for project rating and ranking during the NOFA scoring process.

## Milestones
* **April 2019:** single-project redesign in production

## Contacts
* **Content:** Lubov McKone (lubov.mckone@boston.gov)
* **Product:** Green River

## Documentation
### Running the Report
1. Click on **Reports** on the right navbar
2. Go to the **Data Quality** tab and click on **Project Data Quality Report**
3. Select the agency you want to run a report for and select the checkbox next to the program(s) you wish to run the report for
4. Scroll all the way to the bottom of the page. Select the date range you wish to run the report for and check the **Generate** box. Hit **Run selected reports.**
5. Right now, you won’t get an email when the report finishes. To access the completed report, repeat steps 1 and 2, find the program you ran the report for, and click the reporting period you ran the report for. These should take a few minutes to run. In the future, you will be auto-emailed when they are complete.

### Using the Report

### Data Quality 

_Project Descriptors_

This section lists the project descriptors required for the LSA and the HIC and their values for the selected project. If the project is missing descriptors, they will appear blank here and be listed in the _Data Quality Summary_ section. Providers should contact the HMIS Lead Agency if they require assistance completing missing project descriptors.

_Overview_

This section lists the clients that are enrolled, active, entering, and exiting during the reporting period. For night-by-night projects, active refers to clients with a service or a bed night. For entry-exit projects, enrolled and active clients are the same. Clicking on the numbers provides a client-level drilldown.

_Data Quality Summary_

This section itemizes the project's data quality issues for the reporting period. 

_Bed Utilization_

This section lists the bed inventory closest to the reporting end date, the average nightly clients seen by the program, and divides the two to give the average bed utilization for the reporting period. Programs with significantly low utilization may not be entering all of their clients into HMIS. Programs with significantly high utilization may not be exiting their clients from HMIS. Programs with 0% utilization have likely not completed their bed inventory. 

_Unit Utilization_

This section lists the unit inventory closest to the reporting end date, the average nightly households seen by the program, and divides the two to give the average unit utilization for the reporting period. Programs with significantly low utilization may not be entering all of their clients into HMIS. Programs with significantly high utilization may not be exiting their clients from HMIS. Programs with 0% utilization have likely not completed their unit inventory. 

_Completeness_

This section shows how complete select client-level and enrollment-level data elements are. When a bar is clicked, the list of clients with incomplete values for that data field will be displayed. Users can use this list to find these clients in the front-end system and correct their data where it is applicable and possible. Completeness is calculated only for the populations that each field is collected for, as detailed in the Data Completeness section of the Data Quality Standards and Improvement Plan linked above. For example, income at exit is calculated only for heads of household that exited during the reporting period.

### Outcomes

This section provides a quick look at the project's performance during the reporting period.

_Time In Program_

This section gives the average length of time clients spend in the program, and the distribution. When a bar in the distribution is clicked, the list of clients whose time in the program falls in that bucket will be displayed. 

_Percentage of Clients increasing or retaining income_

This chart show the percentage of clients who have retained or increased their income (cash or non-cash), or increased their income (cash or non-cash) by 20% or more. 

_Percentage of clients exiting to permanent housing_
This chart show the percentage of clients who have exited to permanent housing during the reporting period.

## Status

### 4/22/2019
Report in production for single projects. Currently editing the report for project groups. Data Quality benchmarks need to be updated to reflect the project-specific Data Quality Standards. Performance benchmarks are currently placeholders that require further discussion with the HMIS Working Group.
