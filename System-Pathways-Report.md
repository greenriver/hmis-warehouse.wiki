## Description
The System Pathways Report includes the pathways of clients served by a homeless system. This report can be used to understand:
* The flow of clients served through homeless projects in the CoC, including where clients are entering from and exiting to.
* The demographic breakdown of clients served by the homeless system (race, veteran status, disabling condition, household chronic at entry, or participated in CE.)
* The average days clients are enrolled in a project.

## Universe
The System Pathways Report uses the [Additive Universe Selection](https://github.com/greenriver/hmis-warehouse/wiki/Additive-Universe-Selection).

## Results
**1. Live-Filter**
Report results can be filtered by Race, Veteran Status, Household Type, Head of Household Only, and CE Involved. CE Involved limits the universe to clients who were enrolled in CE.

<img width="596" alt="1" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/a578e7a7-7fb6-4211-aa0e-bb6ba389e10f">

_Example of Live-Filter_

**2. Sankey Chart**
The Sankey Chart displays clients with open homeless enrollments in the selected universe. System Pathways are limited to those that proceed through the continuum. If a client goes backwards within the continuum (from more housed to less housed) the regression is ignored for the purposes of this report unless they first exited to a permanent destination. Clients who exited to a permanent destination and then subsequently enrolled in a homeless project are counted in the Returns to Homelessness category. The progression of least to most housed is as follows:
* Street Outreach (SO)
* Emergency Shelter (ES)
* Safe Haven (SH)
* Transitional Housing (TH)
* PH - Rapid Rehousing (RRH)
* PH - Permanent Supportive Housing (PSH), PH - Permanent Housing (PH), and PH - Other Permanent Housing (OPH)

<img width="616" alt="2" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/a092ebb9-8335-46b6-af80-d62300b1d24c">

_Example of Sankey Chart_

Each pathway through the system displays the percentage of **Entering From** and **Exiting To**. Hovering over pathways also displays the percentages and client count for each pathway. Clicking on a specific pathway (e.g. SO to PH-PSH) opens a page with details of clients for that pathway.

<img width="134" alt="3" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/8db995b6-87fd-4808-ac90-c2d9a5020b92">

_Example of Pathway Detail_



**3. Results Table**
Pathway information is also displayed as tables below the Sankey Chart. The results are divided by project type and include the Clients, Average Days Pre-Move-In, and Average Days Post-Move-In. The tables include the Count and Percentage for clients Entering From and Exiting To.

<img width="617" alt="4" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/62911645-dd7c-48ee-8a78-c832766b864f">

_Example of Results Table_

Clicking on the **Client Details** button opens a page with details of clients for that project type. Details can also be viewed by clicking on the hyperlinks in the Count column of the table.

**4. Demographic Breakdown by Clients and Average Days**
Results can be further analyzed in the Client and Average Days charts. The charts include: Served by Homeless System, Project type, Destination (Client section only), Pre-Move in (Average Days section only) and Returns to Homelessness.

The Demographic Breakdown dropdown can be used to filter the results on the associated bar chart and table. Breakdowns include: Race, Veteran Status, Disabling Condition, Household Chronic at Entry, and Participation in CE. The bar chart will only display results for categories where the client count is greater than one.

<img width="412" alt="5" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/48173f32-6a42-4081-9e54-5aad160cbe35">

_Example of Demographic Breakdown Chart_

<img width="650" alt="6" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/ca4883f9-4307-4f27-9f9c-16b8d436a071">

_Example of Demographic Breakdown Table_

<img width="312" alt="7" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/5cd04583-5a1e-4bc0-95f9-5309e9a63e2c">

_Example of Average Days Chart_


**5. Client Detail**
Client details are available by clicking the blue hyperlinks within the report. Details include: Personal IDs, First Name, Last Name, Race, Disabling Condition, Veteran Status, Stay Length, Days Before Move-In, Days to Return, Household Chronic at Entry, Participated in Coordinated Entry, and Coordinated Entry Assessment.


<img width="633" alt="8" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/b3ab8db3-5c05-487a-85e7-979011e0b7c2">

_Example of Client Detail_

**6. Download**
The report can be downloaded by clicking on the Download button at the top of the report. The report downloads as a PDF of the Sankey Chart and associated table result by project type.


## Revision History
* **7/2024** - Updated race and ethnicity charts
* **9/2023** - Updated for FY2024 HMIS changes, including ES project type separation
* **7/2023**
  * _**Access**_: Limited access to drilldowns to users with “Can view clients” or “Can edit clients” permissions.
  * _**Universe Selection**_: Added Coordinated Entry to the Project Type filter criteria.
  * _**Download**_: Added “Download Report” button that downloads a PDF of the Sankey Chart and associated table result by project type.
  * _**Live-Filter**_
    * _**CE Involved**_: Added new filter for clients With CE Assessment.
  * _**Sankey Chart:**_ Added a description to explain who is included in each node.
  * _**Results Table**_: Added hyperlinks to the count column.
  * **_Bar Charts_**
    * Added a dotted line between rows in each chart.
    * Removed rows from the charts where results are zero.
  * **_Demographic Breakdown_**: Updated dropdown so that a selection updates both “Clients by” and “Average Days by” results.
* **5/2023** - Initially Developed in conjunction with the Michigan Coalition Against Homelessness
## Calculation Notes
* Uses an ordered set of project types to express a client's journey through the continuum.  This is loosely based on the HUD tool STELLA.
