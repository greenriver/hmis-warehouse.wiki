## Description
This workflow documents the process for adding the Age at Time of Enrollment to the HMIS csvs. It can also be used to deidentify client details, by removing client DOB when sharing information in preparation for transferring data to a third party.

## Workflow
1. Navigate to the HUD HMIS CSV Export and queue the report by the desired parameters. If you are planning to transfer this data to a third party, it probably makes sense to hash the data to reduce the risk of transferring SSNs and names to an outside entity.
2. Download the report after it is finished running.  
3. Create Lookup File for Age at Enrollment
   * Create a new Excel document with two tabs and label them Enrollment and Client.
   * Open the Enrollment.csv and Client.csv files in Excel.
   * Copy EnrollmentID, PersonalID, ProjectID, and EntryDate columns from the Enrollment.csv into columns A, B, C, D, respectively, on the Enrollment Tab.

     <img 
      width="296" 
      alt="Picture1" 
      src="https://github.com/user-attachments/assets/666520b1-5e33-4893-9cb5-a5d1cb13c33f">

   * Copy PersonalID and DOB columns from the Client.csv into columns A and B, respectively, on the Client Tab. 

     <img width="226" alt="Picture2" src="https://github.com/user-attachments/assets/7c097bca-f523-48f9-8fff-71a65fb73d35">

   * In the Enrollment tab add two new columns, on E and D, and name them DOB and Age. 

     <img width="447" alt="Picture3" src="https://github.com/user-attachments/assets/cbcee143-c27b-4427-bb87-4ae5c56fd39a">

     * Under DOB add this calculation to the whole column: =VLOOKUP(B2,Client!A:B,2,TRUE). Change the cell format to Date if applicable. 
    
       <img width="435" alt="Picture4" src="https://github.com/user-attachments/assets/ba82f60c-61ff-465a-a902-66f72b2dffec">

     * Under Age add this calculation to the whole column: =ROUND((D2-E2)/365.25,0)
  
       <img width="446" alt="Picture5" src="https://github.com/user-attachments/assets/553c069f-ec69-45f3-878f-62b8336f2756">


   * Copy the Enrollment ID, PersonalID, EntryDate, and Age columns and paste special as Values into a new Excel file and save it as a CSV. 

4. If applicable, remove any other identifiable data from the csv files. 




