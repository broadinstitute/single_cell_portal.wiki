

***
# Please see the Zendesk article [here](https://singlecell.zendesk.com/hc/en-us/articles/360061006151) for the most up-to-date information on creating and sharing annotations in Single Cell Portal
***

## Creating and sharing Single Cell Portal annotations

You can annotate cell populations during or after the creation of a Single Cell Portal study. If a study already exists, anyone who can view the study can directly annotate cell groups using Single Cell Portal tools. Additionally, you can share these new annotations with other portal users. This document provides step-by-step instructions for annotating existing Single Cell Portal studies.

## Creating annotations: Step-by-step instructions

### 1.  Log into [Single Cell Portal](https://singlecell.broadinstitute.org/single_cell) using your Google account. 

### 2. Click on the [study](https://singlecell.broadinstitute.org/single_cell/study/SCP1) you would like to annotate. 
This will direct you to the Study Summary Page.

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/01_Single_cell_portal_welcome.png)   

### 3. Select the "Explore" tab at the top of the page.   

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/02_Summary_page.png)   

### 4. Verify that the study's Explore page has a cell ordination/scatter plot visualization. 
This plot will be necessary for making the annotations. If it exists, proceed by selecting the three, horizontal bar drop-down menu to the left of the page. This will open a list of advanced tools.    

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/03_Explore_tab_menu.png)   

### 5. Select "Create Annotations".   

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/04_Create_annotations.png)   

### 6. Click on the "Select Cells" button.   

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/05_Select_cells.png)   

### 7. Label the group of annotations with a unique name.
In this example, we write "demo-two-groups".

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/06_Annotations_group_name.png)   

### 8. Use the lasso or box tools to select cells of interest. 

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/07_lasso.png)   

### 9. Label the selected and unselected cells.   
On the left of the page, you will be prompted to label the selected and unselected cells. In this example, we select an arbitrary cell population and label it "inner". If you would like to lasso more cell populations, continue selecting cells. Each time you lasso a cell population, a new label option will appear to the left. Repeat the process as needed. **When done, name the unselected group of cells.** Here, we label the unselected cells "peripheral".

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/08-label.png)   

### 10. Click "Create Annotations" to save the annotations.   

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/09_Create_annotations_button.png)   

### 11. Refresh the explore tab and select the "View Options" gear icon.   
The easiest way to refresh is to click on the "Summary" tab, then the "Explore" tab again. Then, select the "View Options" icon to the right of the page.    

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/10_view_options.png)   

### 12. Click on the "Select Annotation" drop-down menu. 
Select your annotation group (i.e. "demo-two-groups").  

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/11_select_annotation.png)   

### 13. View the annotations.
These visualizations are private to you, only you may see them after logging in.   

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/12_view_annotation.png)  

# Annotating cell populations by gene expression

You can identify cell populations using gene expression patterns. In this case, you would first query a gene to view expression and then use the lasso tool on the resulting scatter plot of expression.

### 1. From the explore tab, go to the search bar and type in a gene of interest. 
In the example below, we search for cells expressing the gene "Gad2".

### 2. Select the plot's scatter tab.
You can then use a lasso or box to annotate the cells of interest, using the same steps described above.

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/13-expression-annotations.png) 

# Managing, sharing, and publishing annotations   

Annotations are private and can only be seen by study page owners. You do have the option of deleting and sharing those annotations. 

## Accessing and managing annotations from Single Cell Portal

### 1. Select the profile drop-down menu in the upper right-hand corner.   

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/14_profile_dropdown.png)   

### 2. Select "My Annotations".
This will direct you to an annotations page with options to edit, download, and publish each set of annotations.
   
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/16_My_annotations_page.png) 

The **delete** button allows you to delete your annotation (but not the associated study), and the **edit** button allows you to change label names and share the annotation group. If you are the owner of both the annotation and the study form which it came, you will have an option to **publish** the annotations. This will add the annotations to the original study and make them public, private, or shared based on the permissions of the study.  

## Sharing annotated studies 
You can share a study to which you've added annotations. 

### 1. From the annotation list page, select the edit option for the annotations you want to share.

### 2.  Select the Share Study button.
You will be prompted to add your collaborator's email and a permission type. Note that "View" allows a collaborator to view the annotations and "Edit" allows them to manage the annotation (eg. deleting, editing, sharing).   

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/annotate/17_share_study.png) 

### 4. Select "Submit" to save the new permissions.

# Questions and Feedback
For questions or to provide feedback, please email the [Single Cell Portal team](mailto:scp-support@broadinstitute.zendesk.com).
