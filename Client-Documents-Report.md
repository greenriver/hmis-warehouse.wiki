## Description
The Client Document Report details the number of required or optional documents by client configured in the Universe Selection. 
This report can be used to track:
* If a group of clients have or are missing required or optional documents.
* If a group of clients have or are missing documents that are current. 

## Universe
The report runs when a document type is selected. The universe can be updated by clicking the **Edit** button in the **Select Universe** menu on the left. The **Reporting Period** and **Project Type** must be selected to populate results and can be further limited by additional universe selections. Clients are included in the report based on their enrollments in HMIS projects.  In addition to choosing the HMIS universe you can specify two sets of files or documents you would like to know more about: 
* **Required Files** - Select the documents a client must have.
* **Optional Files** - Select the documents a client should have. 

     <img width="387" alt="Figure1" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/0bb41d9e-570a-4ea5-96ce-5512ed8e0d27">
     _Figure 1. Example of Universe Selection Files_

## Results
### 1. **Viewing Reports**
The report populates after you choose at least one document type. The total number of **Unique Clients** in the chosen universe is displayed at the top of the report. The results are displayed as a table in the report and an expanded view is available in the Excel download. 

### 2. **Summary Table**
The report displays the results alphabetically by client in a table view with the following:
* **Client** - Name of client with link to client profile.
* **Required Documents** - The number of _required_ documents a client has as specified in the Universe Selection. 
* **Optional Documents** - The number of _optional_ documents a client has as specified in the Universe Selection. 
* All **Documents** - The total number of _required_ and _optional_ documents.

     <img width="470" alt="Figure2" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/85d8ce61-8fae-44c3-a96e-8b9ebbd0119f">
     _Figure 2. Example of Results_

### 3. **Download**
The report can be downloaded into Excel and includes additional document details. Each of the documents selected as required or optional will be displayed as separate columns in the report. The date displayed for each document is the effective date set upon original upload, or the date the document was uploaded, if no effective date was specified. If there is no date visible in the column, the client does not have that document. 
* **Warehouse ID**
* **Last Name**
* **First Name**
* **Required Documents** - The number of _required_ documents a client has as specified in the Universe Selection. 
* **Optional Documents** - The number of _optional_ documents a client has as specified in the Universe Selection. 
* **All Documents** - The total number of _required_ and _optional documents_.
* **Document Section Title** - Each document is grouped by type into a specific section. The download displays the name of each specific section with a list of the number of documents in that section and if they are optional or required. The date displayed in the section column is the most-recent date of the document grouped within that section.
   * Example: **Photo ID (1 tags - required)** indicates that in the Photo ID section there is one required document. The name of the required document type, Passport, is listed as a column next to the section name.
* Document Name - Name of the document type.
   * Example: **Passport**

     <img width="649" alt="Figure3" src="https://github.com/greenriver/hmis-warehouse/assets/100704113/3eb83771-4f1b-4508-b778-fe764efe47fd">
     _Figure 3. Example of Document details in Excel Download_


## Revision History
* **8/2023** - Initially developed in conjunction with the City of Boston, Tarrant County and MA EOHLC. 

## Calculation Notes
* Report results are based on the enrollment criteria in the Universe Selection, not the effective dates of the documents. 
* A document type must be selected in order for the report to run.


