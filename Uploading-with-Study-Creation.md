# Uploading during study creation
## Step 1. Upload the study expression Matrix

***Load your study expression matrix file by writing a description of the file, an axis label to use when plotting expression, and choosing a file to upload.***

**Note:** "Skip"/"Next" will allow you to move forward and not add this file but your study will not have visualizations generated until this file is uploaded.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/expression_matrix_enter.png)

***Click "Upload & Save File", this will begin the upload of the file.*** A progress bar is given to help monitor the upload status. This is a two step process, (1) the file is loaded using the browser, then (2) the file is checked and loaded into the portal. Checking and loading the file can take a moment and so is done on our end and an email is sent to you on completion. Loading a file can take a little time depending on the size of the file and your connection speed. During this step please do not navigate away from the page. You are welcome to use your browser in other tabs or other windows of the browser. 
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/expression_load_file.png)

***After completing the upload a notification will be shown on your screen.*** An email will follow once your file is checked and loaded into the portal.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/expression_upload_complete.png)

## Step 2. Upload the study metadata file

***Upload your study metadata file; entering a description of the file/data contained in the file and selecting a file.***

**Note:** "Skip"/"Next" will allow you to move forward and not add this file but your study will not have visualizations generated until this file is uploaded.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/metadata_enter.png)

***Click "Upload & Save File", this will begin the upload of the file.*** A progress bar is given to help monitor the upload status. This is a two step process, (1) the file is loaded using the browser, then (2) the file is checked and loaded into the portal. Checking and loading the file can take a moment and so is done on our end and an email is sent to you on completion. Loading a file can take a little time depending on the size of the file and your connection speed. During this step please do not navigate away from the page. You are welcome to use your browser in other tabs or other windows of the browser. 
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/metadata_upload.png)

***After completing the upload a notification will be shown on your screen.*** An email will follow once your file is checked and loaded into the portal.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/metadata_upload_complete.png)

## Step 3. Upload cluster coordinates

***Load a cluster coordinates files by entering a name, a description of the ordination, entering axes for the plot, and choosing a file to upload.*** The name will be used to refer to the plot in the portal. The description should comment on the biology being displayed and the method generating the plot. The Z axis is optional and only used for 3D plots. You can load as many of these files as you would like.

**Note:** "Skip"/"Next" will allow you to move forward and not add this file but your study will not have visualizations generated until this file is uploaded.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/cluster_enter.png)

***Click "Upload & Save File", this will begin the upload of the file.*** A progress bar is given to help monitor the upload status. This is a two step process, (1) the file is loaded using the browser, then (2) the file is checked and loaded into the portal. Checking and loading the file can take a moment and so is done on our end and an email is sent to you on completion. Loading a file can take a little time depending on the size of the file and your connection speed. During this step please do not navigate away from the page. You are welcome to use your browser in other tabs or other windows of the browser.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/cluster_upload.png)

***After completing the upload a notification will be shown on your screen.*** An email will follow once your file is checked and loaded into the portal. Feel free to use the "+ Add a Cluster File" button to add more files.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/cluster_complete.png)

## Step 4a. Fastq.gz data (Non-human)

***Upload a couple, small fastqs*** If you are loading large or many files, there are better ways to upload to the portal ([more here](https://github.com/broadinstitute/single_cell_portal/wiki/Uploading-Files-Using-Gsutil-Tool)). Make sure "Primary Human Data" is set to No, enter a description, and click on "Choose File" to upload a compressed fastq. ***Please compress (gzip) your fastq files before loading.*** This is important to allow more efficient upload and download of data for portal users.

**Note:** "Next" will allow you to move forward and not add this type of file. You can add it later as needed.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/fastq_enter_nonhuman.png)

***Click "Upload & Save File", this will begin the upload of the file.*** A progress bar is given to help monitor the upload status. This is a two step process, (1) the file is loaded using the browser, then (2) the file is checked and loaded into the portal. Checking and loading the file can take a moment and so is done on our end and an email is sent to you on completion. Loading a file can take a little time depending on the size of the file and your connection speed. During this step please do not navigate away from the page. You are welcome to use your browser in other tabs or other windows of the browser.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/fastq_upload.png)

***After completing the upload a notification will be shown on your screen.*** An email will follow once your file is checked and loaded into the portal. To add additional files select "+ Add a Fastq File", when complete select "Next".
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/fastq_complete.png)

## Step 4b. Fastq.gz data (Human)

***The portal should not store human sequence data, this should be stored in an external biological sequence archive of your choice and then linked to your portal study.*** After securely storing the data in an external repository, you may link that repository here. To store a link, select "Yes" for "Primary Human Data?". Add the link (URL) to the file or study, a name for the linked resource, a description of the sequenced sample(s), and click "Save". To add additional files select "+ Add a Fastq File", when complete select "Next".*

**Note:** "Next" will allow you to move forward and not add this type of file. You can add it later as needed.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/fastq_enter_human.png)

## Step 5. Gene lists

***Load one or many gene lists by entering a name for the list, a description of the file, and choosing a gene list file to upload.*** Lists of genes are important results from transcriptome analysis. Many types of analysis produce a list or group of genes including genes that discriminate biological groupings or express in interesting or novel ways.

**Note:** "Next" will allow you to move forward and not add this type of file. You can add it later as needed.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/gene_list_enter.png)

***Click "Upload & Save File", this will begin the upload of the file.*** A progress bar is given to help monitor the upload status. This is a two step process, (1) the file is loaded using the browser, then (2) the file is checked and loaded into the portal. Checking and loading the file can take a moment and so is done on our end and an email is sent to you on completion. Loading a file can take a little time depending on the size of the file and your connection speed. During this step please do not navigate away from the page. You are welcome to use your browser in other tabs or other windows of the browser.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/gene_list_upload.png)

***After completing the upload a notification will be shown on your screen.*** An email will follow once your file is checked and loaded into the portal. Feel free to use the "+ Add a Gene List File" button to add more files. When finished uploading files, click "Next".
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/gene_list_complete.png)

## Step 6. Miscellaneous

***If you would like to share a file we have not mentioned so far, please share it here. Write a description of the file and choose a file to share.***
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/misc_enter.png)

***Click "Upload & Save File", this will begin the upload of the file.*** A progress bar is given to help monitor the upload status. This is a two step process, (1) the file is loaded using the browser, then (2) the file is checked and loaded into the portal. Checking and loading the file can take a moment and so is done on our end and an email is sent to you on completion. Loading a file can take a little time depending on the size of the file and your connection speed. During this step please do not navigate away from the page. You are welcome to use your browser in other tabs or other windows of the browser.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/misc_upload.png)

***After completing the upload a notification will be shown on your screen.*** An email will follow once your file is checked and loaded into the portal. Feel free to use the "+ Add a Study File" button to add more files.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/misc_complete.png)

***To complete the study upload process, click "Finish".*** You will always be able to come back to your study to add, update, and remove files.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/misc_finished.png)

## Finished!

***Done! You will now see a summary of your study.*** This will cover uploaded files, some information in your files like clusters, and study permissions. If you loaded the required visualization files you may click on "View Study" and explore your data online!
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/study_detailed_summary.png)