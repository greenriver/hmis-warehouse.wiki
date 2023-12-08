## Description
There are five Population Dashboard reports that are divided by household composition and veteran status. These reports can be used to identify the number of clients enrolled, active, entering, and exiting during a specific time period. Additional details include clients that are newly homeless, re-entering homelessness, and exiting to permanent housing. 

The Population Dashboard reports include:
* **Adult and Child Households** - Clients enrolled in homeless projects (ES, SH, SO, TH) where the household has at least one adult (18+) and one child (less than 18).
* **Adult only Households** - Clients enrolled in homeless projects (ES, SH, SO, TH) where the household has at least one adult (18+) and no children (less than 18).
* **All Clients** - Clients enrolled in homeless projects (ES, SH, SO, TH).
* **Child Only Households** - Clients enrolled in homeless projects (ES, SH, SO, TH) where the household has at least one child (less than 18) and no adults (18+).
* **Non-Veteran** - Clients enrolled in homeless projects (ES, SH, SO, TH) where the client is not a veteran.
* **Veteran** - Veteran clients enrolled in homeless projects (ES, SH, SO, TH).

## Universe
The Population Dashboards use the [Simple Universe Selection](https://github.com/greenriver/hmis-warehouse/wiki/Simple-Universe-Selection).

## Results
**1. Overview**
* **Enrolled clients** - Count of distinct clients and households that had an enrollment during the time period. 
* **Active Clients** - Count of distinct clients and households that had a service during the time period.
* **Enterers** - Count of distinct clients and households that started an enrollment during the time period. 
* **Exiters** - Count of clients and households that exited an enrollment during the time period. 

<img width="513" alt="1" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/973e1951-076b-4d38-b6bb-d928a3ae51c6">

_Example of Overview Results_

**2. Census**
* **Monthly Census by Project Type** - A line chart that displays the number of distinct active clients by project type for each month. 

<img width="620" alt="2" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/474fbf7f-7b9d-4370-9510-0586e601e706">

_Example of Monthly Census by Project Type_

**3. Entry and Re-Entry**
* **Newly Homeless** - Count of distinct clients in the universe with their first enrollment into the system within the reporting period.
* **Location at Entry** - The number of newly homeless clients grouped by enrolled project type and divided by the total number of newly homeless clients during the reporting period.
* **Re-Entering Homelessness** - The number of entering clients where the date of their most recent exit is more than 60 days prior to the date of entry.
* **Location at Re-Entry** - The number of re-entering clients grouped by enrolled project type and divided by the total number of re-entering clients during the reporting period.

<img width="588" alt="3" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/9bb69b4e-b13b-4620-835f-ec411bf872be">

_Example of Clients Newly Homeless and Re-Entering Homelessness_

**4. Exits to Permanent Housing**
* **Housed to Date** - The number of distinct clients with a HUD-defined permanent housing destination in the period between July 1, 2014 and the current date.
* **Housed During Reporting Period** - The number of distinct clients with a destination of a HUD-defined permanent housing destination in the reporting period. 

<img width="587" alt="4" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/d7508191-dd77-4cc4-804a-48d88900f6f2">

_Example of Clients Housed by Month_

**5. Download**

There are two download options available at the bottom of the report:
* Supporting Data - Downloads an Excel spreadsheet with clients captured in the report. 
* Report as PDF - Downloads the report as a PDF. 

## Revision History 
* **4/2017** - Initially developed in conjunction with the City of Boston

## Calculation Notes
* Households are defined as clients in the universe who are identified as the head of household for an HMIS-defined household. NOTE: Because a client may be the head of household for more than one HMIS-defined household in a reporting period, households may be undercounted.
