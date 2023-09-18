## Description
The Core Demographics Report provides a detailed breakdown of basic demographic and homeless information. The report can be run by specific projects, households, and demographics. 

## Universe
The report runs with default prompts when first accessing the data. The universe can be updated by clicking the **Edit** button in the **Select Universe** menu on the right.  
* **General**
  * **Project Type** - Defaults to Only Homeless Projects: ES, SO, SH and TH. The list of project types can be updated by selecting Custom and adding/removing project types. 
  * **Including CE Homeless at Entry?** - Including Coordinated Entry enrollments where the prior living situation is homeless (16, 1, and 18) will include these clients even if they do not have an enrollment in one of the chosen project types.
  * **Including CE Current Living Situation Homeless** - Including Coordinated Entry enrollments where the client has at least two homeless current living situations (16, 1, and 18) within the report range. These clients will be included even if they do not have an enrollment in one of the chosen project types.
  * **Require Service** - If checked, a client must have at least one service or contact during the chosen date range. If unchecked, an overlapping enrollment will suffice. The default selection of Require Service can be configured on the Admin Dashboard> Site config.
  * **Reporting Period** - Defaults to a one year period, but can be adjusted to a specific time frame less than a year long.
  * **Comparison Period** - Defaults to **None** but can be adjusted to include the **Same period**, **prior year** and **Prior Period**.  The **Same period, prior year** includes the same report range going back a year. The **Prior Period** takes the same range from the report and moves it back so the comparison period ends the day before the reporting period starts. 
  * **Projects & Funding** - Funding Sources, Data Sources, Organizations, Projects, and Project Groups.  
  * **Household**- Household Type and Only Head of Household.
  * **Demographics** - Sub-Population, Races, Ethnicities, Age Ranges, Genders, Veteran Statuses, Times Homeless in Last Three Years, Disability Type, Indefinite and Impairing, DV Status, and Chronically Homeless.

  ![Universal Selection](report-guide-images/core-demographics/Figure1.png)
  _Figure 1. Universe Selection_

## Results
### 1. **Viewing Reports**
The report populates results upon navigation to the report. The total number of clients and households are displayed at the top of the report. Additional sections are displayed as tables within the report. If a Comparison Period is selected, the results will be displayed adjacent to the Reporting Period. 

The count in each of the tables also serves as a link to a list of clients and basic demographic information. If sections are loading slowly, click Section not loading? A new tab will open in the browser with the information from that section

![Results from Core Demographics Report](report-guide-images/core-demographics/Figure2.png)

_Figure 2. Results from Core Demographics Report_

### 2. **Adults and Children by Gender and Average Age**
There are two tables that count the number of individuals and average age by gender. The first table includes Adults over the age of 18; the second table includes Children under the age of 18. Individuals may be counted in multiple gender categories, but the All category includes an unduplicated count for each table. 

![Children by Gender and Average Age](report-guide-images/core-demographics/Figure3.png)

_Figure 3. Children by Gender and Average Age_

### 3. **Age Breakdowns**
The Age Breakdowns table includes a count and percentage for each age range. Age is determined by the age of the individual at entry or the start of the report range, whichever is greater. The age ranges under 24 vary to accommodate specific age requirements for youth projects. 

![Age Breakdowns](report-guide-images/core-demographics/Figure4.png)

_Figure 4. Age Breakdowns_

### 4. **Gender Breakdowns**
The Gender Breakdowns table includes a count and percentage for each gender. Individuals may be counted in multiple gender categories. This section includes an expanded view of gender breakdowns by Age Range. 

![Expanded View of Gender Breakdowns](report-guide-images/core-demographics/Figure5.png)

_Figure 5. Expanded View of Gender Breakdowns_

### 5. **Race and Ethnicity Breakdowns**
Race and Ethnicity Breakdowns are included in two different tables. Each table includes the count and percentage by race or ethnicity. Individuals that have multiple race selections are captured under Multi-racial. 

![Race Breakdowns](report-guide-images/core-demographics/Figure6.png)

_Figure 6. Race Breakdowns_

### 6. **Indefinite and Impairing Disabilities**
The Indefinite and Impairing Disabilities table includes a breakdown of disability type by count and percentage. Disabilities are calculated from the entire client record, even if the data collection occurred outside the chosen date range and project set. An individual will be included in the disability table if they have a disability type that is recorded as indefinite and impairing and there are no subsequent ‘No’ responses for that disability. Individuals may be counted in multiple disability categories.

A summary of total persons with a disability, identified as indefinite and impairing, is captured in the At Least One Disability row of the table.

![Indefinite and Impairing Disabilities](report-guide-images/core-demographics/Figure7.png)
_Figure 7. Indefinite and Impairing Disabilities_

### 7. **Relationship Breakdowns**
The Relationship Breakdowns table includes a count and percentage for each relationship to the head of household. 

![Relationship Breakdowns](report-guide-images/core-demographics/Figure8.png)
_Figure 8. Relationship Breakdowns_

### 8. **DV Victim/Survivor**
The DV Victim/Survivor table includes a count and percentage of domestic violence victims and survivors. The second table includes the time from which the most recent incident occurred. The percentages in this table are based on the total number of persons identified as a victim or survivor. 

![DV Victim/Survivor](report-guide-images/core-demographics/Figure9.png)

_Figure 9. DV Victim/Survivor_

### 9. **Number of Times and Number of Months on the Streets, ES, or SH in the Past 3 Years**
There are two tables that include the homeless history by the number of time and number of months on the streets, ES, or SH in the past 3 years. Both tables include the count and percentage of each breakdown. The results in this table come from the most recent enrollment within the date range for each client.  

![Number of Times on the Streets, ES or SH in the Past 3 Years](report-guide-images/core-demographics/Figure10.png)

_Figure 10. Number of Times on the Streets, ES or SH in the Past 3 Years_

### 10. **Prior Living Situation**
The Prior Living Situation table includes a breakdown of prior living situations by count and percentage. The results in this table come from the most recent enrollment within the date range for each client.  

![Prior Living Situation](report-guide-images/core-demographics/Figure11.png)

_Figure 11. Prior Living Situation_

### 11. **Household Types**
The Household Types table includes a breakdown of households by count and percentage. Households are based on the count of Heads of Household for each type. The total number of households is calculated in the All household types row.

![Household Types](report-guide-images/core-demographics/Figure12.png)

_Figure 12. Household Types_

### 12. **Clients in Projects**
The Clients in Projects table includes a count of clients by project. Individuals may be counted in multiple projects.

![Clients by Projects](report-guide-images/core-demographics/Figure13.png)

_Figure 13. Clients by Projects_

## Revision History
* **8/2023**
  * _**Download**_- Added Personal ID to Client Download.
  * _**Disability**_ - Added client details to the disability table. 
* **4/2022** - Added the ability to filter by cohort inclusion
* **3/2022** - Added additional gender breakdowns
* **12/2021** - Adjusted Chronic calculation to use chronic at entry instead of Chronic at PIT
* **9/2021** - Updated gender calculations for the FY 2022 HUD HMIS changes
* **11/2020** - Added a filter option to expand the chosen universe to include clients with a Coordinated Entry enrollment indicating they were homeless prior to entry, even if Coordinated Entry isn't included in the chosen universe
* **11/202** - Added detail drill-downs for various metrics
* **10/2020** - Initially developed in conjunction with MCAH

## Calculation Notes
* Calculations in the Core Demographics report do not significantly differ from standard reporting practices.  As noted, some metrics use the most-recent enrollment only.