The **Records Page** is used to search and access specific record documents on the MC Connect Platform. Multiple search parameters can be used together to pinpoint specific records. Record details can then be reviewed or the original file can be downloaded.

### Search Parameters - There are several parameters that can be used together to narrow down a search. 
* **Record Name** - This is the name of the record (This can be changed in the record Detail)
* **Project Name** - This is the display name of the project (This is from the raw file uploader)
* **Pk(Record Number)** -This value is associated with the Run Number. This value can also be used in a range.
* **QC1 Range** - This functions the same as the Pk range tool but it functions for the QC1 (or Protein by default parameter. You can modify this name in the settings tab.)
* **Notes** - This would be used to find a record with specific keywords in the notes. Notes are usually typed after data is processed
* **Description** - This would be used to find a record with specific keywords in the Description. The description is usually written during the file uploading process.
* **Record Creator** - This will only display records created by the selected user
* **Instrument Serial** - Serial ID given by a specific tool used to collect data
* **Time from & Time up to** - This search option is used to find a specific time frame for the record. You can set a range of potential dates and it will display every record recorded between those two dates.
* **Java Search** - This search feature is different from the rest of the search functions because it searches everything and looks for the input in every possible location. This is very useful for quick searches or if you don't know the name of the parameter you are searching.

If you know that the record you are looking for happened between un 400 and 500 write 
```
400-500
```
If you only want to see your first 100 runs Write
```
-100
```
If you only want to see every run after 1000 runs Write
```
1000
```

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



## Figure 1
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/8773a5fa-c310-472f-a3dc-35035bd84b93)

## Figure 2
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/a3d49eaa-2f94-4b28-834c-089b9c44ab51)