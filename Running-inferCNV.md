# How to run inferCNV in Single Cell Portal

[Single Cell Portal](https://portals.broadinstitute.org/single_cell) supports running inferCNV workflows and visualizing results in interactive genomic heatmaps on the web.  InferCNV is an analysis method for inferring copy number variations (CNVs) from single-cell RNA-seq data.  It is useful for researching cancer genomes.  Running inferCNV in SCP is an easy way to explore your RNA-seq cancer data and share insightful visualizations with other researchers.

This tutorial will get you up and running with inferCNV in SCP by stepping through an example analysis workflow.  It should take 15-30 minutes.  Reach out to (<a href="scp-support@broadinstitute.zendesk.com">scp-support@broadinstitute.zendesk.com</a>) or on the [#scp Slack channel](https://broadinstitute.slack.com/messages/C9YSEMSFR/) with any questions or comments.  

By the end, you will reproduce the following interactive visualization in Single Cell Portal:

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/infercnv/infercnv_image1.png)

## 1: Set up your example study

Before running the example inferCNV workflow, you will need to get test data, create a study, and sync existing example data into it.
### 1a: Fetch test data

First, fetch test data from GitHub like so:
```
mkdir ~/scp_infercnv
cd ~/scp_infercnv
git clone https://github.com/broadinstitute/single_cell_portal
cd single_cell_portal
git checkout ew-refine-infercnv
git checkout 46893f7
cp WDL/infercnv/test_data/oligodendroglioma_* ..
```

Ensure your expected test data was copied successfully:  
```
ls -l ../oligodendroglioma_*
```

You should see:  
```
../oligodendroglioma_expression_downsampled.counts.matrix.txt 
../oligodendroglioma_observation_clusters.test.txt
../oligodendroglioma_metadata.test.txt                        
../oligodendroglioma_reference_clusters.test.txt
```
### 1b: Create study
Create a study at [https://portals.broadinstitute.org/single_cell](https://portals.broadinstitute.org/single_cell) by clicking the menu at upper right and “Add a Study”.  Name your study “inferCNV walkthrough for \<your name>”, e.g. “inferCNV walkthrough for Alice”.  Any unique study name will do.  Select “Public: No” to ensure your walkthrough is only visible to you. Then, select “FireCloud Billing Project: \<your billing project name>”. Note: if you would like to use our analysis test billing project that is free of charge, please contact us at <a href="mailto:scp-support@broadinstitute.zendesk.com">scp-support@broadinstitute.zendesk.com</a>.

Your study is ready.  It should look like this (with your name, not “eweitz”, in the “Name” field):

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/infercnv/infercnv_image2.png)

Click “Create study” after you have reviewed the form.

### 1c: Upload test data
That brings us to the upload wizard.  Here we will add the test data files we fetched from GitHub.  In the “Upload Expression Matrix File” tab, click “Choose file” and select “**oligodendroglioma_expression_downsampled.counts.matrix.txt**” from the **scp_infercnv** folder in your home directory.  Select “human” for the “Species
Field”. Click “Upload & Save File”, then “Next”.  Under the “Metadata” tab, click “Upload Data File” and select “**oligodendroglioma_metadata.test.txt**”.  Click “Upload & Save File”, then “Next”. 

In the “Clusters” tab, write “**Observations**” in the “Name” field, then click “Upload Data File” and select “**oligodendroglioma_observation_clusters.test.txt**” and “Upload & Save File”.  In tab same tab, click the blue “Add a Cluster File” button, write “**References**” in the “Name” field, then click “Upload Data File” and select “**oligodendroglioma_references_clusters.test.txt**” and “Upload & Save File”.  Then click “Next”.

You’re done uploading data!  Click “Next” until you get to “Finish”, and click it. Then click “View Study”.  In the resulting Study Overview page, you will see the “Analysis” tab.  Click it to see Single Cell Portal’s analysis workflow submission interface.


## 2: Run inferCNV in SCP

With your study created, we will now select our workflow, declare its inputs, and submit the workflow to FireCloud, review our data layout, then sync submission outputs.

### 2a: Submit workflow

In the “Analysis” tab, scroll down to the “Submit a Workflow” section.  Select the “infercnv-beta” under the “Workflow” drop down menu, then click “Next”.  

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/infercnv/infercnv_image3.png)

Now we will declare our workflow inputs.  If you are familiar with FireCloud, you will notice that specifying workflow inputs in SCP is simpler and easier, because there are fewer inputs and many of them enable selection of pre-supplied options.  

Here is what you need to fill for submission inputs to run inferCNV in SCP (take care to use quotations marks where shown!):

**infercnv.delimiter: "\t"**  
**infercnv.matrix_file: oligodendroglioma_expression_downsampled.counts.matrix.txt**  
**infercnv.obs_cluster_file: Observations**  
**infercnv.obs_cluster_name: Observations**  
**infercnv.observation_cell_annotation: "Sample"**  
**infercnv.ref_cluster_file: References**  
**infercnv.ref_cluster_name: References**  
**infercnv.ref_group_name: "Sample"**  
**infercnv.reference_cell_annotation: "Sample"**  

It should look like this:
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/infercnv/infercnv_image4.png)
You’re all set.  Click “Submit Workflow”!
### 2b: Review data layout
Now that we have submitted the workflow, we will wait until it completes.  In the meantime, let’s review our input parameters and data layout.

Your workflow will likely take less than 15 minutes to complete.   While it runs, let’s discuss our submission’s input parameters.

The inferCNV workflow in SCP requires designating some cells as reference (i.e. normal) cells.  This provides baseline expression values that yield more precise CNV classification among  observation (i.e. tumor) cells.  Reference cells are labeled in our reference cluster file.

Reference cell parameters include:
**infercnv.ref_cluster_file: References**  
**infercnv.ref_cluster_name: References**  
**infercnv.reference_cell_annotation: "Sample"**  

Open **oligodendroglioma_references_clusters.test.txt**, the reference cluster file.  This is the cluster file you named “**References**”.  The “**Sample**” value for **infercnv.reference_cell_annotation** corresponds to the “Sample” cell annotation heading in oligodendroglioma_references_clusters.test.txt.  This file contains only reference cells; the 44 rows represent the reference cells in this example dataset.  

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/infercnv/infercnv_image5.png)
_Figure 1: Excerpt of oligodendroglioma_references_clusters.test.txt, the example cluster file containing reference cells._

The final parameter for references is:

**infercnv.ref_group_name: "Sample"**

This corresponds to the cell annotation heading in our references cluster file, **oligodendroglioma_references_clusters.test.txt**.  In this case the value “Sample” for ref_group_name is also the value for reference_cell_annotation.  That may not be so in your other datasets.  In that case, remember that ref_group_name corresponds to the name of the SCP annotation containing references with values that will label observation cells, and reference_cell_annotation corresponds to the name of the SCP annotation with values that will be used to label reference cells.

The SCP inferCNV workflow also requires designating some cells as observation (tumor) cells.  These cells are labeled in our observation cluster file.

Observation cell parameters are as follows:

**infercnv.obs_cluster_name: Observations**  
**infercnv.observation_cell_annotation: "Sample"**

Open **oligodendroglioma_observations_clusters.test.txt**.  This is the cluster file you named “**Observations**”  This file contains only reference cells; the 144 rows represent the observation cells in this example dataset.  Note that the The “**Sample**” value for **infercnv.observation_cell_annotation** corresponds to the “Sample” cell annotation heading in the metadata file you uploaded in Step 1c above.  

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/infercnv/infercnv_image1.png)

_Figure 2: Excerpt of oligodendroglioma_observations_clusters.test.txt, the example cluster file containing observation cells._


### 2c: Sync submission outputs
Now check your workflow’s status by refreshing the “Analysis” page you are on.  Once it says “Succeeded”, click the “Sync” button.  In the resulting “Sync Study Data”, we will sync our workflow outputs from FireCloud into our study.  Find in-page the “**ideogram_exp_means__Observations--Sample--group--cluster.json**” -- the beginning of file name it will contain a random submission.  In the small form for that JSON file, select “Species: human” then select “Genome assembly: GRCh37”.

Your sync form should look like this; note the field contents in the last “Sync” form:
 
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/infercnv/infercnv_image7.png)
Then click the green “Sync” button for your JSON file.  Click your browser’s back button, then click “Explore”.  You should see a “Genome” tab.  If not, refresh after a minute and the “Genome” tab should be ready.

## 3: Explore genomic heatmap
The Explore tab is where we will visualize and interact with inferCNV results in a genomic heatmap.  Click the “Genome” tab, then “View Options” at right.  In the menu that expands from right, select “Load cluster: Observations” and for “Select annotation” select “Sample” under “Cluster-based”.  You should see the following options and the Ideogram.js interactive genomic heatmap showing inferCNV results:

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/infercnv/infercnv_image8.png)

Congratulations, you have successfully run inferCNV in Single Cell Portal!  

Here, you can filter by cluster label (e.g. “malignant_MGH36”) and also adjust margins between chromosomes.  The genomic heatmap shows averages within each cluster of the expression values processed by inferCNV.

# Data requirements
Running inferCNV in Single Cell Portal has a few data requirements:
* Expression matrix must be a square, dense matrix file that ends in ".txt" and is not gzipped.
* Expression matrix must be < 4 GB.