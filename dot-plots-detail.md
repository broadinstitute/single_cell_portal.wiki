# Viewing multiple gene expression summaries     

Dot plots are often used when visualizing multiple genes/isoforms over groups of cells (or other labels provided by the study creators). This dot plot is created by searching multiple gene (S100b Glt1d1 Lmx1b Gabarapl2 Tmem119 Cx3cr1 Cd68 Pdgfra Olig1 Mbp Mog Sox10) in the study from [Brain MD70](https://singlecell.broadinstitute.org/single_cell/study/SCP478/single-nuclei-dataset-sn-vta-md720#study-summary). You can search these genes yourself in the [Explore tab](https://singlecell.broadinstitute.org/single_cell/study/SCP478/single-nuclei-dataset-sn-vta-md720#study-visualize) of the study.

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/visualization/dot-plot.png)

These plots show both the magnitude of expression (i.e. average expression over the group) and prevalence (i.e. proportion of cells expressing the gene/isoform) of the gene's activity. These summaries combined help give an overview of sparse measurements like single-cell transcriptomics.

# Scaled mean expression
The color of each dot represents scaled mean expression of the cells associated with each column label in the dot plot. Scaling is relative to each gene’s expression for all cells in the selected clustering. (0.5 = the mean gene expression across all cells in the clustering)