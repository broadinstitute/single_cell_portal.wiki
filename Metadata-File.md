## Metadata file

**Purpose:** This file provides metadata describing cells in the study. The metadatum provided in this file are interpreted as either "group" (categorical/factor) or "numeric" (continuous) data. These metadata are available throughout the visualization portal. Metadata will be available to paint cell plots. Categorical metadata will paint the cells with discrete color panels (as discrete groups, each with their own color). Continuous metadata will paint cells as a gradient of color. Not only do these metadata determine color on plots of cells, when viewing genes across cells these metadata are also used. If a categorical metadata is currently being viewed and a gene is searched, the gene will be viewed as boxplots, each boxplot of cells a group in the metadata. If continuous metadata is currently being viewed, gene will be plotted against the metadata as a scatter plot. There is no restriction on the number of metadata to make available. These metadata will be globally available to all plots; if you would like metadata to be restricted to a specific plot of cells, include it in coordinates file used to make that specific plot.

**Format:** This is a tab delimited file with one required column and two required rows.

_Columns:_ The first column is required and contains cell names, one should include all cells given in the expression file. Additional columns are different metadata to be viewed. **Please note, cell names should match other cell names in other study files**

_Rows:_ The first of the two rows starts with the entry "NAME", after this the name of the metadata contained in each column is given. This is the name users will see and select in the portal. The second row starts with "TYPE" and then contains the value "group" or "numeric" describing the column of metadata. Additional rows describe a cell, given first a cell name and then metadata entries. The cell names should match cell names in other files. Please try to use descriptive metadata, naming groups in ways others will understand as they view them. Please use alphanumeric characters; underscores are also valid.

[Example Metadata File](https://github.com/broadinstitute/single_cell_portal/blob/master/demo_data/metadata_example.txt)

**Note:** Required for study visualization.

```
# To check the format of your file use the script verify_portal_file.py
# Requires python 3.x
python verify_portal_file.py --metadata_file metadata_example.txt
```