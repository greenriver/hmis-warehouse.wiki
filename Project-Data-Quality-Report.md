## Project Description
The project data quality report serves as a comprehensive view of how an HMIS project or project group meets various data quality goals as set forth in the [Boston Data Quality Standards and Improvement Plan](https://docs.google.com/document/d/1ytdOmOuvFMO_-wTrVwMs77uusEbBIFOD1eMM3ClWLUU/edit) 

## Value Added
The project data quality report acts as a tool that the CoC and HMIS Lead Agency can use to communicate to providers how they are contributing to the overall data quality of the HMIS System. This report can be used for HMIS data quality monitoring, CoC project monitoring, and for project rating and ranking during the NOFA scoring process.

## Milestones
* **April 2019:** single-project redesign in production
* **June 2019:** Project group redesign in production

## Contacts
* **Content:** Lubov McKone (lubov.mckone@boston.gov)
* **Product:** Green River

## Documentation
### Running the Report
1. Click on **Reports** on the right navbar
2. Go to the **Data Quality** tab and click on **Project Data Quality Report**
3. Select the agency you want to run a report for and select the checkbox next to the program(s) you wish to run the report for
4. At the bottom of the page, select the date range you wish to run the report for and check the **Generate** box. Hit **Run selected reports.**
5. You will be auto-emailed when your report is complete.

### Accessing Old Reports

**Method One:**
1. Click on **Reports** on the right navbar
2. Go to the **Data Quality** tab and click on **Project Data Quality Report**
3. Expand the agency, and click the name of the program  you want to view old reports for
4. This will bring you to to a page listing all previous reports run for this program. You can access these reports by clicking the linked reporting periods. 

**Method Two:**
1. Click on **Data sources** on the right navbar
2. Select the data source for the program you want to view old reports for
3. Find and click on the program you want to view old reports for
4. Under the header for the program, click "View Reports" under "Project Data Quality Reports"


### Using the Report

### Data Quality 

**Project Descriptors**

This section lists the project descriptors required for the LSA and the HIC and their values for the selected project. If the project is missing descriptors, they will appear blank here and be listed in the _Data Quality Summary_ section. Users should refer to [this guide](https://docs.google.com/document/d/1MeVbRpyagYaqOBYSMR5sOwHf9JKnphtXyfmk-I0n1mk/edit?usp=sharing) for assistance completing missing project descriptors.

**Overview**

This section lists the clients that are enrolled, active, entering, and exiting during the reporting period. For night-by-night projects, active refers to clients with a service or a bed night. For entry-exit projects, enrolled and active clients are the same. Clicking on the numbers provides a client-level drilldown.

**Data Quality Summary**

This section itemizes the project's data quality issues for the reporting period. 
* **Percent of Enrolled Clients active** If a low percentage of enrolled clients are active, this indicates that the program needs to exit enrollments that are no longer active.
* **Bed Utilization** Programs with significantly low utilization may not be entering all of their clients into HMIS. Programs with significantly high utilization may not be exiting their clients from HMIS. Programs with 0% utilization have likely not completed their bed inventory.
* **Unit Utilization** Programs with significantly low utilization may not be entering all of their households into HMIS. Programs with significantly high utilization may not be exiting their households from HMIS. Programs with 0% utilization have likely not completed their unit inventory. 
* **Project Descriptor Completeness** This section lists the project descriptors that the project is missing. Users should contact the HMIS Lead Agency if they require assistance completing missing project descriptors.
* **Data Completeness** This section lists the fields that have high missing rate. Users can dig deeper into who these fields are missing for in the Data Completeness section of the report.
* **Timeliness** This section shows whether data is being entered into the front-end system in a timely fashion. The CoC's goal is that enrollments are entered into the front-end system within 14 days, and that exit assessments are completed in the front-end system within 14 days of a client's last service. 
* **DOB on or after entry date** This section will display a list of clients with invalid Dates of Birth. These Dates of Birth should be corrected in the front-end system.
* **No service in the final month of enrollment** This section will display a list of clients who have not had a service within the last month. These clients should be exited from the program.
* **Service after exit** This section will display a list of clients who have had a service after they have been exited from the program. These clients need to be enrolled into the program again so that their services can be associated with an enrollment.
* **Incorrect Household Type** This section will display a list of clients who have a household type that is incompatible with the type of household served by the program. The information should be corrected in the front-end system. This section is not relevant for CoCs where families and individuals can utilize the same programs.
* **Enrollments with No Service** This section will display a list of clients who have enrollments with no service. Users should verify this information in the front-end system and contact the HMIS Lead with potential issues. 

**Bed Utilization**

This section lists the bed inventory closest to the reporting end date, the average nightly clients seen by the program, and divides the two to give the average bed utilization for the reporting period. 

**Unit Utilization**

This section lists the unit inventory closest to the reporting end date, the average nightly households seen by the program, and divides the two to give the average unit utilization for the reporting period. 

**Completeness**

This section shows how complete select client-level and enrollment-level data elements are. When a bar is clicked, the list of clients with incomplete values for that data field will be displayed. Users can use this list to find these clients in the front-end system and correct their data where it is applicable and possible. Completeness is calculated only for the populations that each field is collected for, as detailed in the Data Completeness section of the Data Quality Standards and Improvement Plan linked above. For example, income at exit is calculated only for heads of household that exited during the reporting period.

### Outcomes

This section provides a quick look at the project's performance during the reporting period.

**Time In Program**

This section gives the average length of time clients spend in the program, and the distribution. When a bar in the distribution is clicked, the list of clients whose time in the program falls in that bucket will be displayed. 

**Percentage of Clients increasing or retaining income**

This chart show the percentage of clients who have retained or increased their income (cash or non-cash), or increased their income (cash or non-cash) by 20% or more. 

**Percentage of clients exiting to permanent housing**

This chart show the percentage of clients who have exited to permanent housing during the reporting period.

## Status

### 4/22/2019
Report in production for single projects. Currently editing the report for project groups. Data Quality benchmarks need to be updated to reflect the project-specific Data Quality Standards. Performance benchmarks are currently placeholders that require further discussion with the HMIS Working Group.
