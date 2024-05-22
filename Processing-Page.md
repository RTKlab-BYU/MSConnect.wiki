In MS Connect files are uploaded, they can then be run through a processing app.

### 1. Current Data Processing Apps - 
Shows which processing apps are installed on MS Connect. Clicking on the processing app to 

   ### Processing Methods
      1. PD 2.5 processor
      2. DIA NN Processor

   ### Future Processing Methods
      1. Maxquant 2 processor - Generates error 404
      2. PD 3.0 processor - Generates error 404
      3. FragPipe processor - Generates error 404
      4. FragPipe processor prerelease - Generates error 404

### 2. Current Workers Status
For each processor, there is a worker that is associated. 
The worker comes from the [Proteomics Data Processor](https://github.com/RTKlab-BYU/Proteomics_Data_Processor)

### 3. Search Queue -
2. Search Queue - Search parameters can be used to modify the table at the bottom of the page to show more specific data. This can be used to isolate a specific record or to compare similar records. 
 - Queue Pk - Searches for the record number. The record number is created when the record is uploaded according to what number record in the system it is. This can be used as a range.
 - Contain record - Searches for the record number. The record number is created when the record is uploaded according to what number record in the system it is. This can be used as a range.
 - Process Name - 
 - Process Creator - 
 - QC1 range - 
 - Process apps - 
 - Finish time from and finish time up to - 

### 4. Data Processing Queue - 
shows the last 100 processed records. 

3. Secondary Search
While the parameters above are used for organizing the table to specific details, this search function is used to modify and search through the created table itself. To use simply type the line of text that is on the table into the box. Multiple different lines can be used as long as they are separated by a space.

For example, The record in question is known to have a peptide count of 1920, and the acquisition is known to of been made on April 4th with the extra_withdraw method recorded in the name. In this case, multiple data types can be searched for as long as they are separated by a space. This is how it would look

1920 Apr-04 extra_withdraw
If struggling to find the tool, it is displayed in [Figure 3](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Record-Page#figure-3) along with an example of how it can be used.

### Figure 1: The Processing Page when it is first opened up.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/8290539f-6e71-4111-af07-d0a620044a19)

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/1bd362ba-d8d1-4483-a962-e44cfb454c8d)
