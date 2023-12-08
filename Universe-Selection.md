The Universe Selection is a set of prompts that are configured by the user to run a report in the Warehouse. There are four commonly used versions of Universe Selection in the Warehouse, including Additive, Live, Simple, and Project Search. Note that additional filters may be visible on specific reports and are noted in individual report documentation. 

# Additive Universe Selection 
Reports using the Additive Universe Selection use two sets of filters to run a report. The first filterset includes:
* **Date** - This may include a Start Date, End Date, and Comparison Period. 
* **CoC Code(s)** - Limits results to specific CoC(s). The CoC filter may be hidden if the warehouse does not operate across CoCs.

_Example of CoC on Additive Universe Selection_

The second filterset is the **Projects to Include** which is limited by the CoC selection. This prevents projects from outside the CoC from being selected. The selection of Projects to Include are additive, meaning that if a single project and project type is selected, the report will run for all projects in the project type and the chosen project. The Projects to Include are filtered by:
* Projects
* Organizations
* Data Sources
* Project Groups
* Project Types 

The available projects, project types, and project groups may be limited by the calculations used in the report. For example, the CoC Performance Measurement Report limits projects to those used in the backing SPM (ES, SO, SH, TH, and PH) and does not include projects such as CE as a selection option. 

Based on the filter selections a list of Projects Included is displayed next to the Projects to Include filters. 


_Example of Projects to Include on Additive Universe Selection _

Some reports with the Additive Universe Selection can be further limited by Funding Source or Household. Selecting a limit such as Funding Source will also determine which Projects or clients are Included. 

_Example of Limits on Additive Universe Selection_

# Live Universe Selection
Reports with a Live Universe Selection may run with default prompts when first accessing the data. The **Reporting Period** and **Project Type** must be selected to populate results and can be further limited by additional selections. Prompts within the **Projects & Funding Sources** and **Demographics** sections adhere to the following:
* The prompts use **“OR”** logic when more than one option is selected within a single prompt. For example if HUD: ESG Shelter and HUD: ESG Homelessness Prevention are selected in the Funding Source, the results will include all projects that have either HUD: ESG Shelter **OR** HUD: ESG Homeless Prevention. 
* The prompts use **“AND”** logic when selections are made across more than one prompt. For example if Blue Mountain is selected in the Data Source and Yes is selected in the Veteran Status, the results will include only clients within the Blue Mountain Data Source that are veterans. 

Prompts are categorized by section and include:

* General
  * **Population by Project Type** - Must be selected for a report to populate results. Reports often default to Only Homeless (ES - Entry/Exit, ES - NBN, TH, SO, SH), but can be adjusted by clicking the Custom option. 
  * **Included CE homeless at entry?** - Including Coordinated Entry enrollments where the prior living situation is homeless (101, 116, and 118) will include these clients even if they do not have an enrollment in one of the chosen project types.
  * **Including CE Current Living Situation Homeless** - Including Coordinated * Entry enrollments where the client has at least two homeless current living situations (101, 116, and 118) within the report range. These clients will be included even if they do not have an enrollment in one of the chosen project types.
  * **Require Service?** - If checked, a client must have at least one service or contact during the chosen date range. If unchecked, an overlapping enrollment will suffice. This filter is only applicable for Night-by-Night Emergency Shelters (nbn ES) and Street Outreach (SO) projects and will not * impact other project types. This filter was developed specifically for SO and nbn ES projects to have the option of excluding persons with an open enrollment but without a service (e.g. Bed Night or CLS) within the timeframe. 
  * **Require Active Release of Information** - If checked, a client must have an active ROI to be included in the universe.
  * **Reporting Period** - Report periods are limited by the Maximum range for Live Reports included in the Admin Dashboard. 
  * **Comparison Period** - Includes results for the “Same Period, Prior Year,” “Prior Period,” and “Prior Federal Fiscal Year.” 


* **Projects & Funding**
Prompts in the section limit results to selections that were made. 
  * **Funding Sources** - Limits results to projects that have a specific Funding Source(s). 
  * **Data Sources** - Limits results to projects within a Data Source(s). 
  * **Organizations** - Limits results to projects within an organization(s).
  * **Projects** - Limits results to a project(s).
  * **Project Groups** - Limits results to projects within a Project Group(s).
  * **Cohorts** - Limits results to clients within a cohort(s). 

* **Demographics** 
Prompts in the section limit results to selections that were made. 
  * **Only Heads of Household** - Checkbox that limits results to clients identified as the Head of Household.
  * **Sub-Population** - Limits results to clients within a specific household composition(s) or population. 
  * **Race** - Limits results to clients with a specific race(s).
  * **Age Range** - Limits results to clients within a specific age range(s).
  * **Gender** - Limits results to clients with a specific gender(s).
  * **Veteran Status** - Limits results to clients with a specific veteran status. 
  * **Times Homeless in the Last Three Years** - Limits results to clients that were homeless a specific number of times the last three years. 
  * **Disability Type** - Limits results to enrollments with the chosen disabilities during the reporting range. 
  * **Indefinite and Impairing** - Limits results to enrollments with indefinitely and impairing disabilities during the reporting range. 
  * **DV Status** - Limits results to occurrences of DV in the chosen category that were reported during the chosen range, indicating they had occurred within the past year.
  * **Chronically Homeless** - Limits results to clients that were chronically homeless at entry as defined in the HUD HMIS Glossary.

_Example of Live Universe Selection_

# Simple Universe Selection
The Simple Universe Selection includes a basic set of filters for a report run. Every selected prompt will further limit the results of the report. Selections include:
* Start/End Date
* CoCs
* Projects 
* Organizations
* Data Sources
* Project Groups
* Project Types

_Example of Simple Universe Selection_

# Project Search Universe Selection
The Project Search Universe Selection is a two-step process. The first step is to search for the project(s). The second step is to choose projects or project groups and queue the report

**1. Project Search **
Narrow down the set of projects used to run the report by Data Sources, Organizations, Projects, Project Groups, and Project Types. Click Find Projects.

_Figure 1. Example of “Project Data Quality” report where “Blue Mountain” is selected under “Data Sources”_

**2. Choose Projects/Project Groups and Queue the Report **
Based on the Project Search, a list of Organizations and Projects will populate on the screen. Select the desired projects by clicking on the checkbox next to individual projects or by clicking the checkbox next to an organization. Selecting the checkbox next to the organization will select all projects at the organization.

_Figure 2. Example of All projects Selected at an Organization_

After projects are selected, navigate to the bottom of the screen under **Actions**. Select **Generate** if you would like the new version of the report to be generated immediately. Select Email if you would like the report emailed to contacts associated with the organizations or projects. If only the Email option is selected, a new report will not run; instead it will send the most recent report for each of the chosen projects. If the projects don’t have prior reports, nothing will be sent or run.

Organization contacts will receive an email for each project report generated within that organization. Project contacts will only receive reports for the project for which they are associated. No email will be sent unless the **Email** checkbox is checked.

Contacts will not have access to the client-level details of the report unless they are logged in with a user account with the correct permissions.

Add the desired Start and End date for the report and click **Run Selected Reports**.
 _Figure 3. Example of Generate and Email Actions Selected for a Timeframe_
