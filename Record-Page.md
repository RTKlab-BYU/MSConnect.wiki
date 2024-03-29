The **Records Page** is used to search and access specific record documents on the MC Connect Platform. Multiple search parameters can be used together to pinpoint specific records. Record details can then be reviewed or the original file can be downloaded. At the bottom of the page there is a table that displays the last 100 latest runs. 

### Record Table - This table displays the last 100 runs recorded in the system. This table will change according to the parameters set.
* **Pk** - When a run is recorded it is given a Pk or Record Number in the order it was recorded. Clicking on this number will redirect you to the Record Detail page.
* **Name** - The display name of the project
* **Protein** - QC number1
* **Peptide** - QC number2 
* **PSM** - QC number3 
* **MS2** - QC number4
* **Tool** - displays which processer was used to analyze the data
* **File** - Clicking this downloads the file to your computer
* **Acquisition** - This is when the record was first recorded 
* **Creator** - displays the user that created the record
* **Notes** - displays any notes recorded on the record

### Specific Search - Several parameters can be used together to narrow down a search to a specific record or records.
* **Record Name** - The name of the record (This can be changed in the record Detail)
* **Project Name** - The display name of the project (This is imported from the Raw File Uploader)
* **Pk(Record Number)** - Every time a record is made it is given a Pk or Record Number in the order it was created. This Search function is [range-compatible](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Records/_edit#using-a-range).
* **QC1** - This searches the QC1 values of each record. This Search function is [range-compatible](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Records/_edit#using-a-range). The QC1 by default settings represents the number of proteins in the record, this can be changed in the [Settings Page](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Settings).
* **Notes** - This searches for keywords in the recorded notes. Notes are added on the [Record Detail Page](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Record-Details)
* **Description** - This searches keywords within the Description. (This is imported from the Raw File Uploader)
* **Record Creator** - This narrows down the selection to a single users records
* **Instrument Serial** - This searches for a specific Serial ID given by the machine used to collect data.
* **Time from & Time up to** - This is used to search according to a specific time frame. To use this parameter put a start date in the "Time From" category and the end date in the "Time Up To" category. This will give you every record created between those set times.

### JavaScript Search 
- This feature is different from the rest of the search functions because it searches everything and looks for the input in every possible location. This is very useful for quick searches or if you don't know the name of the parameter you are searching. It is not labeled, It is located in the red box in [Figure 2](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Records/_edit#figure-2)

### Using Custom parameters 
Ex.
```
Instrument Serial Number(instrument_sn):EXRFSN40230
```

**Custom parameter & Custom value**
   - if an important parameter isn't present in the search tool Use this to find it


Ex. for "SPE SN(spe_sn):30"
```
Custom Parameter
spe_sn
Custom Value
30
```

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
This is what the Records Page looks like after files are inserted into MS connect

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/8773a5fa-c310-472f-a3dc-35035bd84b93)

## Figure 2 
The red box shows the location of the JavaScript Search feature.

![311048074-8773a5fa-c310-472f-a3dc-35035bd84b93](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/fce40f8f-3579-4c88-9753-6b9d72a80b13)
