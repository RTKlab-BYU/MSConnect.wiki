MS Connect is Organized into 8 different tabs. Each tab provides specific advantages in Proteomic Data management

# Dashboard
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/51652548-9fc1-4d35-85f3-cdf2bf41a751)

The Dashboard is important for storage within MS Connect
- Pie charts are provided that display the amount of used and free storage in the four storage folders
- It displays important information about the Program
    - Hours since the last restart
    - Number of runs recorded
    - Number of users
    - Total drive usage and capacity
    - Total free space
    - Last Update

3 charts are displayed to show the activity of users and the program as a whole. The first shows the Activity of Users, the Second shows the activity for the program as a whole per month for 30 months, and the third shows activity for the last 12 months.
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/f8b23616-418c-40b2-81c9-9e4efed1c1f7)

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/25f9915e-ddad-4a7a-b384-f2d9bd565a34)

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/80fdebe8-79bc-4011-a57f-0a919f2d2922)

# Visualization
The visualization tool displays a collection of tools that can be used to visualize data. When first installed the Visualization tab will look like this

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/6ea9e8ae-d7c7-4e69-98f4-0aa508bbcdf1)

To install visualization tools click the "Get More" button to move to the [App Center](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Understanding-MS-Connect#app-center) page.

# Processing


# Records
The view Records tab is used to search the database for previously recorded data.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/8773a5fa-c310-472f-a3dc-35035bd84b93)

There are several parameters you can use to search for data. To help you better understand the parameters that may be searched 

**Record Name**
   - Run Name of File

**Project Name**
   - This is the display name of the project

**Pk(Record Number)**
   -This value is associated with the Run Number. This value can also be used in a range.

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
**QC1 Range**
   - This functions the same as the Pk range tool but it functions for the QC1 (or Protein by default parameter. You can modify this name in the settings tab.)

**Notes**
   - This would be used to find a record with specific keywords in the notes. Notes are usually typed after data is processed

**Description**
   - This would be used to find a record with specific keywords in the Description. The description is usually written during the file uploading process.

**Record Creator**
   - This will only display records created by the selected user

**Instrument Serial**
   - Serial ID given by a specific tool used to collect data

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

**Time from & Time up to**
   - This search option is used to find a specific time frame for the record. You can set a range of potential dates and it will display every record recorded between those two dates.

**Java Search**
   - This search feature is different from the rest of the search functions because it searches everything and looks for the input in every possible location. This is very useful for quick searches or if you don't know the name of the parameter you are searching.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/a3d49eaa-2f94-4b28-834c-089b9c44ab51)
   -
Each of these Parameters can be used interchangeably to isolate the exact record you are looking for with ease


# Settings


# Advanced


# Logout
This button returns you to the login Screen

# Help
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/e63e7a9f-f0ee-40c6-b0f0-0d652e5d3be8)


# App Center
The App Center is used to download and install processing and visualization apps for analyzing data 

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/951a6c95-1560-47ff-9c4e-3649a0140f13)
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/6983f9fd-a96f-4cf4-a8ab-92a880c367c9)

To install an app click "Download to my PDM" under the action column

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/4b70f256-c405-4d65-8e1e-7f5b4f297319)

Now scroll down to the bottom of the page and click Install on the application you desire to use.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/7d032633-b654-4368-85a8-20e467fd5cc7)

Now scroll down and click enable in the same location

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/12dfd66e-c367-4383-971e-7532eef527d0)

Now the app will be present in the processing or visualization tab. You can disable and uninstall through a similar process.


# Advanced Settings


# Record Details
This page displays important data related to the selected file. In the Records tab, this is the Data that is searched to assist in finding records. All important data relating to a file is recorded here.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/1af60010-5de3-4be5-9efe-3fa692984b1c)
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/2502811a-2866-40f1-a19e-a32458876276)


