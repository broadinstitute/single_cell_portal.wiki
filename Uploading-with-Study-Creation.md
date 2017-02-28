# Uploading during study creation
## Step 1. Expression Matrix

***Load your expression matrix file by writing a description of the file, an axis label to use when plotting expression, and choosing a file to upload.***

**Note:** "Skip"/"Next" will allow you to move forward and not add this file but your study will not have visualizations generated until this file is uploaded.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/expression_matrix_enter.png)

***Click "Upload and Save File", this will begin the upload of the file.*** A progress bar is given to help monitor the upload status. This is a two step process, (1) the file is loaded using the browser, then (2) the file is checked and loaded into the portal. Checking and loading the file can take a moment and so is done on our end and an email is sent to you on completion. Loading a file can take a little time depending on the size of the file and your connection speed. During this step please do not navigate away from the page. You are welcome to use your browser in other tabs or other windows of the browser. 
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/expression_load_file.png)

***After completing the upload a notification will be shown on your screen.***
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/uploading_after_created/expression_upload_complete.png)

## Step 2. Primary cluster coordinates

***Load the primary cluster coordinates file by writing a description of the ordination and choosing a file to upload.*** The description on the cluster could comment of the biology being displayed and the method generating the ordination. This will be the main visualization showing the relationship between all cells in the study.

**Note:** "Skip"/"Next" will allow you to move forward and not add this file but your study will not have visualizations generated until this file is uploaded.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_2.png)

***Click "Start Upload", this will begin the upload of the file.*** This step could take time depending on the size of the file and your connection speed. During this step please do not navigate away from the page. You are welcome to use your browser in other tabs or other instances of the browser. A progress bar is given to help monitor the upload status.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_2_button.png)

## Step 3. Expression matrix

***Load the expression matrix file by writing a description of the matrix and choosing a file to upload.*** The description of the matrix could comment on the study (biology / treatments) and technology generating the measurements. You may also want to mention the units of the expression being uploaded.

**Note:** "Skip"/"Next" will allow you to move forward and not add this file but your study will not have visualizations generated until this file is uploaded.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_3.png)

***Click "Start Upload", this will begin the upload of the file.*** This step could take time depending on the size of the file and your connection speed. During this step please do not navigate away from the page. You are welcome to use your browser in other tabs or other instances of the browser. A progress bar is given to help monitor the upload status.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_3_button.png)

## Step 4. Subcluster coordinates

***Load one or many subcluster coordinates files by writing a description of the file and choosing a file to upload.*** This file is not required unless you studied subsets of cells in the study in addition to all cells in the study as a whole. Often groups of cells are identified as a population sharing biology that is interesting and are studied separately to explore finer resolution within that population. This file allows you to show an ordination of such a subcluster.

**Note:** "Next" will allow you to move forward and not add this type of file. You can add it later as needed.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_4.png)

***Click "Start Upload", this will begin the upload of the file.*** This step could take time depending on the size of the file and your connection speed. During this step please do not navigate away from the page. You are welcome to use your browser in other tabs or other instances of the browser. A progress bar is given to help monitor the upload status.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_4_button.png)

***When finished uploading files, click "Next".***
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_4_next.png)

## Step 5. Gene lists

***Load one or many gene lists by writing a description of the file and choosing a file to upload.*** Panels of genes are important results from transcriptome analysis. Many types of analysis produce a list or group of genes including panels that discriminate biological groupings or express in interesting or novel ways.

**Note:** "Next" will allow you to move forward and not add this type of file. You can add it later as needed.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_5.png)

***Click "Start Upload", this will begin the upload of the file.*** This step could take time depending on the size of the file and your connection speed. During this step please do not navigate away from the page. You are welcome to use your browser in other tabs or other instances of the browser. A progress bar is given to help monitor the upload status.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_5_button.png)

***When finished uploading files, click "Next".***
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_5_next.png)

## Step 6. Fastq.gz data (Non-human)

***Upload one or more compressed fastq file by writing a description of the sample sequenced and choosing a file.*** Please compress (gzip) your fastq files before loading. This is important to allow more efficient upload and download of data for portal users.

**Note:** "Next" will allow you to move forward and not add this type of file. You can add it later as needed.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_6.png)

***Click "Start Upload", this will begin the upload of the file.*** This step could take time depending on the size of the file and your connection speed. During this step please do not navigate away from the page. You are welcome to use your browser in other tabs or other instances of the browser. A progress bar is given to help monitor the upload status.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_6_button.png)

***To add additional files select "+ Add a Fastq File", when complete select "Next".***
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_6_next.png)

## Step 6. Fastq.gz data (Human)

***The portal should not store human sequence data, this should be stored in an external biological sequence archive of your choice and then linked to your portal study.*** After securely storing the data in an external repository, you may link that repository here. To store a link, select "Yes" for "Primary Human Data?".

**Note:** "Next" will allow you to move forward and not add this type of file. You can add it later as needed.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_human_select_yes.png)

***Add the link (URL) to the file, a description of the sequenced sample, and click "Save".*** 
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_human_add_url.png)

***To add additional files select "+ Add a Fastq File", when complete select "Next".***
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_human_add_another.png)

## Step 7. Miscellaneous

***If you would like to share a file we have not mentioned so far, please share it here. Write a description of the file and choose a file to share.***
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_7.png)

***Click "Start Upload", this will begin the upload of the file.*** This step could take time depending on the size of the file and your connection speed. During this step please do not navigate away from the page. You are welcome to use your browser in other tabs or other instances of the browser. A progress bar is given to help monitor the upload status.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_7_button.png)

***To complete the upload process, click "Finished".*** You will always be able to come back to your study to add, update, and remove files.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_step_7_finished.png)

## Finished!

***Done! You will now see a summary of your study.*** This will cover uploaded files, some information in your files like clusters, and study permissions. If you loaded the required visualization files you may click on "View Study" and explore your data online!
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/upload_finished_1.png)