![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/0865cf7c-4494-4821-9d67-271627a5567c)

### Settings

**Hide Other users** - Display only the user's data and conceal all other data. (Default settings can be set in the Admin settings.)

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/90008c9d-a654-47a2-9681-eddc60f653a8)


**Automatic QC Setting** - The quality control process for individual runs is automated using the combination of the selected processing application and preset. The format for this combination is specified as process_app_pk + "qc" + preset_number, for example, "1qc2" represents processing application 1 with preset 2.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/8b26bbe2-442e-4164-a779-e97ee9d36693)


**QC 1 Name**

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/3fe2d901-55e5-4ea1-9fa2-3123d9be8582)

**QC 2 Name**

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/c1850a82-6623-4b7c-b5e8-4e57988cf0a1)

**QC 3 Name**

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/dfc485fb-ea2f-4a3e-9f62-230372f586fc)

**QC 4 Name**

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/10822d17-fece-437b-9634-a57e64e8913d)


**Automatic Workflow Settings** - A tool that automates the process of starting a processing task once a full study is completed. It works by searching for keywords in the sample records (factor_8_name, and factor_8_value). If the last uploaded record's "factor_8_name" is "study_group" and the last four characters of "factor_8_value" are "last", the selected tool will gather all the records within the same project name and study group (by removing the "last" from the "factor_8_value") and use the specified processing app and preset to initiate the processing task.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/4f8d8afe-e89e-4849-8909-21381a6c01ea)

**Replace Original Data with mzML format**

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/610369fd-348b-4433-b0ce-8b7d93652cd0)

**Enable Extraction Information From Upload File**

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/367641f7-7308-4b66-92e2-5d41d4f48149)

**Save**

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/7bcd2d05-afad-4062-be71-aa0c7b17f915)

**Advanced System Settings**

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/7ac66e0c-d3f8-4c34-93fc-20908486a38a)







    


   * **hide_othersresult**: Display only the user's data and conceal all other data.(If the admin enables secret mode in the system settings, the system will always conceal data belonging to other users and only display the user's own data.)
   * **QC_pro_tool**: The quality control process for individual runs is automated using the combination of the selected processing application and preset. The format for this combination is specified as process_app_pk + "qc" + preset_number, for example, "1qc2" represents processing application 1 with preset 2.
   * **workflow_tool**: The workflow_tool is a tool that automates the process of starting a processing task once a full study is completed. It works by searching for keywords in the sample records (factor_8_name, and factor_8_value).If the last uploaded record's "factor_8_name" is "study_group" and the last four characters of "factor_8_value" are "last", the workflow_tool will gather all the records within the same project name and study group (by removing the "last" from the "factor_8_value") and use the specified processing app and preset to initiate the processing task.
   * **qc_1_name**: The name displayed in the record page for output_QC_number_1. The default is "Protein"
   * **qc_2_name**: The name displayed in the record page for output_QC_number_2. The default is "Peptide"
   * **qc_3_name**: The name displayed in the record page for output_QC_number_3. The default is "PSM"
   * **qc_4_name**: The name displayed in the record page for output_QC_number_4. The default is "MS2"

![image](https://user-images.githubusercontent.com/77813931/217332448-ae3c1e9f-112a-407f-813b-7e7ca3180196.png)



### Upsettings for pro or staff users(Options only accessible in admin interface (pdm_server/admin/):
   * **conversion_settings**: Json file settings for docker image, command before file and command after file
   * **replace_raw_with_mzML**: replace the uploaded raw file with the converted mzML file (deleting the uploaded raw file) or keep the uploaded raw file. 
![image](https://user-images.githubusercontent.com/77813931/217333041-274d2425-6323-4139-9ae4-5fafc05e32d5.png)

