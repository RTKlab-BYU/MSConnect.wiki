This page is used to search through the database for specific records. 

### Search Parameters

There are several parameters you can use to search for data. To help you better understand the parameters that may be searched 

**Record Name** - Run Name of File

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/78913634-427f-4e1b-b875-8ee2952d31d2)


**Project Name** - This is the display name of the project

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/322bd2dc-0417-4755-9998-377b44acd1b5)


**Pk(Record Number)** -This value is associated with the Run Number. This value can also be used in a range.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/f429c6f8-80c4-43af-b713-d777e77f987b)

If you know that the record you are looking for happened between un 400 and 500 write 
```
400-500
```
If you only want to see you first 100 runs Write
```
-100
```
If you only want to see every run after 1000 runs Write
```
1000
```
**QC1 Range** - This functions the same as the Pk range tool but it functions for the QC1 (or Protein by default parameter. You can modify this name in the settings tab.)

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/a7dc27ff-2bd1-4b60-836b-32146b2e5f67)

**Notes** - This would be used to find a record with specific keywords in the notes. Notes are usually typed after data is processed

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/442743ba-2b89-4b11-ac4a-ec5b12135b46)

**Description** - This would be used to find a record with specific keywords in the Description. The description is usually written during the file uploading process.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/d82c2147-a9f1-4921-9cf5-8f02b03e2c26)

**Record Creator** - This will only display records created by the selected user

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/8816b963-24f1-471c-ad95-3f82ee38c2dd)

**Instrument Serial** - Serial ID given by a specific tool used to collect data

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/c45fed7f-ef42-4da8-80a8-4ff8111e6999)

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

**Time from & Time up to** - This search option is used to find a specific time frame for the record. You can set a range of potential dates and it will display every record recorded between those two dates.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/ab620ca4-a1af-4d4f-91b9-51d7260d737d)

**Java Search** - This search feature is different from the rest of the search functions because it searches everything and looks for the input in every possible location. This is very useful for quick searches or if you don't know the name of the parameter you are searching.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/a3d49eaa-2f94-4b28-834c-089b9c44ab51)
   -
Each of these Parameters can be used interchangeably to isolate a record.



## Figure 1
```
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/8773a5fa-c310-472f-a3dc-35035bd84b93)
```

## Figure 2
```

```

