For every record recorded in MS Connect, a Record Detail page is made. Detail pages displays display this data in an easy-to-access way. A Record Detail can be accessed by clicking the Pk value on the table in the View Records Page. The page is organized into two columns to compact the data and make it easier to read. If the record is for an individual .raw file then an interactive plotty chart will be provided.

The functions of this page include
- modify the record detail's Description, 
- set the record to auto-delete, 
- add notes, 
- modify the run name,
- download original stored data files,
- update the names of the original stored data files,
- attach additional files to the record
- compare two records
- delete the record from the database

### Left Column
* **Run ID** is a numerical value assigned to each record in the order that they were recorded
* **Project Name** is the name you assigned to the project
* **User** is the user assigned to the project
* **Description** This is passed on data from the [Raw file uploader](). It should display a description of the data
* **Instrument Model** is an output from the machine the data was processed by
* **Column SN** describes information about the column
* **Deletes after 3 Months/Temp data** tells the program how long to hold onto your program before it deletes this data
* **Upload Time** is the time when the record was uploaded
* **Plottly Chart** - to learn more about this graph details are explained
* **Type Notes here** is a section where notes can be taken and stored about the data
* **Save updates**
* **Compare** Insert a run ID to be compared and click compare to display the two plotly graphs over each other.

### Right Column
* **Run Name** is the name of this specific record data file
* **QC Data** is data that is recorded after the record is run through a processor. By default QC number1 is protein, QC number2 is peptide, QC number3 is PSM, and QC number4 is MS2. This is dependent on the type of data file that is being run. The QC time is when the data has been published.
   * **Last QC tool**
   * **Last QC Time**
   * **Last QC number1**
   * **Last QC number2**
   * **Last QC number3**
   * **Last QC number4**
* **Acquisition Start Time** is when the file was uploaded and started Processing
* **Instrument Serial Number** is a serial ID that is given based on the machine the data was collected from. 
* **SPE SN** The serial number created by the uploader
* **All Storage links** display where this record is stored in the storage. If you change the **Run Name**, save, and run "Update File name" it will change the name of the file
* **Add Attachments** is a section that allows for any file type to be uploaded. This is important if you store data on a document and want to store it with the record.
* **Delete** is clicked if the record needs to be deleted

### Figure 1: Record Details page
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/1af60010-5de3-4be5-9efe-3fa692984b1c)
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/2502811a-2866-40f1-a19e-a32458876276)

### Figure 2: 
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/3875f6b0-8d1c-4330-96eb-b1f2317a297a)