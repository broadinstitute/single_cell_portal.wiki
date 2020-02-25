There are many interactive visualizations made available in the [Single Cell Portal](https://singlecell.broadinstitute.org/single_cell). These visualizations will be automatically generated when the appropriate data is uploaded to the portal.  

# Visualizations (Summary)   

* Cell Ordinations (eg. PCA, t-SNE, UMAP) ([Details](https://github.com/broadinstitute/single_cell_portal/wiki/scatter-plots-detail))  
 
Visualization used to show (at a high level) cells that are related. Clusters of cells are often of interest. These (scatter) plots are available in both 2 and 3 dimensions.   

* Violin Plots ([Details](https://github.com/broadinstitute/single_cell_portal/wiki/violin-plots-detail))  

Plotted to show a gene/isoform's expression over groups of cells (or other labels provided by study creators). Violin plots tend to work better than boxplots given the zero-inflated or multimodal nature of the data.   

* Dot Plots ([Details](https://github.com/broadinstitute/single_cell_portal/wiki/dot-plots-detail))   

Often used when visualizing multiple genes/isoforms over groups of cells (or other labels provided by the study creators). These plots show both the magnitude of expression (eg. average expression over the group) and prevalence (eg. proportion of cells expressing the gene/isoform) of the gene's activity. These summaries combined help give an overview of sparse measurements like single-cell transcriptomics.   

* Heat maps ([Details](https://github.com/broadinstitute/single_cell_portal/wiki/heat-maps-detail))   

This visualization is used in many fields that leverage multivariate statistics and is commonly used in Computational Biology. In the portal, this visualization shows the gene/isoform expression of multiple genes in individual cells. This visualization is used as a higher resolution representation of portal dot plots.   

* Ideograms ([Details](https://github.com/broadinstitute/single_cell_portal/wiki/ideogram-detail))   

This visualization enables one to view gene expression organized by genomic region. Specifically, average gene expression is shown along chromosomes and stratified by cell groups (or other labels provided by study creators).   
 
* Genome Browser (IGV) ([Details](https://github.com/broadinstitute/single_cell_portal/wiki/genome-browser-detail))   

Sequence data provided in BAMs can be explored in genome browsers in the portal. This allows read level data to be viewed and explored.   