The **Records Page** is used to search and access specific record documents on the MS Connect Platform. Multiple search parameters can be used together to pinpoint specific records. Record details can then be reviewed or the original file can be downloaded. At the bottom of the page, there is a table that displays the 100 latest runs. 

### Record Table - The data table displays the last 100 runs recorded in the system. This table will change according to the parameters set.
* **Pk** - When a run is recorded it is given a Pk or Record Number in the order it was recorded. Clicking on this number will redirect you to the Record Detail page.
* **Name** - Displays the name of the record
* **Protein** - Displays the QC number 1, pulled information from the data processor. The name of this column can be changed on the settings page.
* **Peptide** - Displays the QC number 2, pulled information from the data processor. The name of this column can be changed on the settings page.
* **PSM** - Displays the QC number 3, pulled information from the data processor. The name of this column can be changed on the settings page.
* **MS2** - Displays the QC number 4, pulled information from the data processor. The name of this column can be changed on the settings page.
* **Tool** - Displays the tool used to analyze the data.
* **File** - Displays how big the records data file is. Clicking this downloads the file to your computer.
* **Acquisition** - Displays the time the inquisition was started. If no inquisition was made, displays when the record was first uploaded to the database.
* **Creator** - Displays the user that created the record.
* **Notes** - Displays any notes recorded on the record.

### Specific Search - Search parameters can be used to modify the table at the bottom of the page to show more specific data. This can be used to isolate a specific record or to compare similar records.
* **Record Name** - Search for keywords in the name of the record
* **Project Name** - Search for keywords within the display name of the project (This is imported from the Raw File Uploader)
* **Pk(Record Number)** - Searches for the record number. The record number is created when the record is uploaded according to what number record in the system it is. This can be used as a [range](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Record-Page/_edit#using-a-range).
* **QC1** - Searches through the **QC1 value** of each record. Can be set as a [range](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Records/_edit#using-a-range). The QC1 by default settings represents the number of proteins in the record, this can be changed in the [Settings Page](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Settings).
* **Notes** - Searches for keywords in the recorded notes. Notes are added on the [Record Detail Page](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Record-Details)
* **Description** - Searches keywords within the Description. (This is imported from the Raw File Uploader)
* **Record Creator** - Only displays records created by a specific user.
* **Instrument Serial** - Searches for a specific Serial ID given by the instrument that created the records data file. 
* **Time from & Time up to** - Narrows display to only show records created between these two times.

### Secondary Search 
After all of the parameters are set and a table is created this search function is used to narrow down the table quickly. It can be used to search data that is displayed on the table. It searches for data in specific organizations separated by spaces. 

For example, let's say I'm searching for a QC1 of 2270, a QC2 of 1440, a QC3 of 10034, and a QC4 of 10084. To find this record the search would look like this:
```
2270 1440 10034 10084
```
In real situations, all data types might not be available. Fragments of data can be used too. knowing that the QC1 has a 27 and that the tool used was DIA NN Processor, the search can still be narrowed down
```
27 DIA NN Processor
```

If struggling to find the tool, it is displayed in [Figure 3](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Records/_edit#figure-3)

### Using Custom parameters
If there is a specific parameter that needs to be searched but there isn't a preset parameter to search, the **Custom parameter & Custom value** can be used to search for it. 

In this example, we are looking for records that were created by the same instrument. In the Record Detail, the information looks like this:
```
SPE SN(spe_sn):30D
```
To isolate just files created by this instrument set the **Custom parameter** to **spe_sn** and the **Custom value** to **30D**. After clicking search only Records with the **spe_sn** of **30D** will be displayed.

### Using a Range
A range is used when looking for a group of records or for narrowing down a search to specific parameters. 

It can be used in three different ways. First, parameter to parameter. This is done by first inserting your smaller parameter followed by a hyphen and the bigger parameter.
```
300-500
```
Second, is used to search from 0 to the parameter. This is done by inserting a hyphen followed by the parameter.
```
-500
```
Third, is used to search from the parameter to infinity. This is done by inserting the parameter.
```
500
```

### Example Search

## Figure 1
A screenshot of the Records Page when opening it after records have been uploaded to the database.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/8773a5fa-c310-472f-a3dc-35035bd84b93)

## Figure 2
A screenshot of the table that is displayed at the bottom of the record Page.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/6ead508f-cae0-499f-b671-81749dd160e0)


## Figure 3
A screenshot of the Records Page, the red box shows where the secondary search function is.

![311048074-8773a5fa-c310-472f-a3dc-35035bd84b93](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/fce40f8f-3579-4c88-9753-6b9d72a80b13)

A Screenshot of the secondary search in use. In this case, the information provided is that there are 2936 proteins and the acquisition was done on April 4th

![Screenshot 2024-04-04 141251](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/732ae34d-9eb5-4c80-a120-7627522cdb38)
