The Settings page is specific to local user settings within MS Connect. 

* **Hide Other users** - Display only the user's data and conceal all other data. (Default settings can be set in the Admin settings.)
* **Automatic QC Setting** - The quality control process for individual runs is automated using the combination of the selected processing application and preset. The format for this combination is specified as process_app_pk + "qc" + preset_number, for example, "1qc2" represents processing application 1 with preset 2.
* **QC 1 Name** - The name displayed in the record page for output_QC_number_1. The default is "Protein"
* **QC 2 Name** - The name displayed in the record page for output_QC_number_2. The default is "Peptide"
* **QC 3 Name** - The name displayed in the record page for output_QC_number_3. The default is "PSM"
* **QC 4 Name** - The name displayed in the record page for output_QC_number_4. The default is "MS2"
* **Automatic Workflow Settings** - A tool that automates the process of starting a processing task once a full study is completed. It works by searching for keywords in the sample records (factor_8_name, and factor_8_value). If the last uploaded record's "factor_8_name" is "study_group" and the last four characters of "factor_8_value" are "last", the selected tool will gather all the records within the same project name and study group (by removing the "last" from the "factor_8_value") and use the specified processing app and preset to initiate the processing task.
* **Replace Original Data with mzML format**
* **Enable Extraction Information From Upload File**
* **Save**
* **Advanced System Settings** - Clicking this button takes you to the Advanced Admin settings for data storage. [Advanced Settings Wiki page](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/wiki/Advanced-System-Settings)
