For every record recorded in MS Connect, a Record Detail page is made. Detail pages displays this data in an easy-to-access way. A Record Detail can be accessed by clicking the Pk value on the table in the View Records Page. The page is organized into two columns to compact the data and make it easier to read. If the record is for an individual .raw file then an interactive Graph will be provided.

The functions of this page include
- modify the record detail's Description
- set the record to auto-delete
- add notes
- modify the run name
- download the original stored data files
- update the names of the original stored data files
- attach additional files to the record
- compare two records
- delete the record from the database

### Left Column
* **Run ID** - A numerical value assigned to each record in the order that they were created.
* **Project Name** - The name of the project this record is a part of.
* **User** - The user assigned to the project.
* **Description** - A statement describing the record was created. The Description is passed on data from the [Raw file uploader](https://github.com/RTKlab-BYU/Raw_File_Uploader).
* **Instrument Model** - The output from the machine the data was processed by.
* **Column SN** - Describes information about the column.
* **Deletes after 3 Months/Temp data** - If set to yes, the record will be removed from the database after 3 months.
* **Upload Time** - The time when the record was uploaded
* **Interactive Graph** - An interactive graph users can use to visualize the data. How to read and interact with the graph is explained in the [Analyzing Interactive Graphs Diagrams Page](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Analyzing-Interactive-Graphs-Diagrams).
* **Type Notes here** - Notes about the record can be written and saved here.
* **Save updates** - Saves all changes made to the Record Detail.
* **Compare** - Insert a run ID to be compared and click compare to display the two Graphs overlayed over each other.

### Right Column
* **Run Name** - The name of this specific record data file.
* **QC Data** - Data created after being inserted into a processor. By default QC number1 is protein, QC number2 is peptide, QC number3 is PSM, and QC number4 is MS2. This is dependent on the type of data file that is being run.
   * **Last QC tool** - Processor used on the record.
   * **Last QC Time** - Time the processor was finished.
   * **Last QC number1** - The first data value to come from the processor, usually represents Proteins.
   * **Last QC number2** - The second data value to come from the processor, usually represents peptide.
   * **Last QC number3** - The third data value to come from the processor, usually represents PSM.
   * **Last QC number4** - The fourth data value to come from the processor, usually represents MS2.
* **Acquisition Start Time** - The time the Processor started.
* **Instrument Serial Number** - A serial ID that is given based on the machine the data was collected from. 
* **SPE SN** - The serial number created by the uploader
* **All Storage links** - Display where this record is stored in the storage. To change the **Run Name**, save, and click "Update File name" to change the name of the file. Clicking on the storage link downloads a copy of the file.
* **Add Attachments** - Allows for any file type to be uploaded and stored with the Record Detail.
* **Delete** - When clicked the record will be deleted.

### Figure 1: Record Details page
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/1af60010-5de3-4be5-9efe-3fa692984b1c)
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/2502811a-2866-40f1-a19e-a32458876276)

### Figure 2: Interactive Graph, an example of what the graph looks like
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/3875f6b0-8d1c-4330-96eb-b1f2317a297a)