Several files are associated with uploading studies. Each section here describes a file, indicates their use, and provides an example. Depending on the wishes of the study owner, these files can also be received as a part of study downloads.

# Primary Sequencing Files
## Fastq

Fastq files contain sequence and sequence quality information. We encourage you to load primary fastq files of non-human samples. Sequence files derived from human samples should be placed in a biological sequence archive and linked to your study. Loading a non-human fastq file or a link to human fastq files in an external archive are both supported. When loading data it is possible to set a date for data before which download is not allowed. This "embargo" period can be used if you want to load data into the study for the review process but not want the data to be downloaded until acceptance of the reviewed publication.

To learn more about fastq files and their format try [this Wikipedia Entry](https://en.wikipedia.org/wiki/FASTQ_format).

**Note:** Not required for study visualization.

# Analysis Description Files
## Cluster Coordinates File

This file creates the main ordination of cells in the study. This is a tab delimited file of three columns: cell name, x coordinate, and y coordinate.

[Example Cluster Coordinates File](https://github.com/broadinstitute/single_cell_portal/blob/master/demo_data/cluster_coordinates_example.txt)

**Note:** Required for study visualization.

## Cluster Assignments

[Example Cluster Assignments File](https://github.com/broadinstitute/single_cell_portal/blob/master/demo_data/cluster_assignments_example.txt)

**Note:** Required for study visualization.


## Expression Matrices

[Example Expression Matrices File](https://github.com/broadinstitute/single_cell_portal/blob/master/demo_data/expression_matrix_example.txt)

**Note:** Required for study visualization.

## Marker Gene Lists

[Example Marker Gene Lists File](https://github.com/broadinstitute/single_cell_portal/blob/master/demo_data/marker_gene_list_example.txt)

**Note:** Required for study visualization.

## Other

There is an option to upload an "Other" type file. Please use this to upload files you find important to communicate or document the findings of your study that are not supported specifically. Please make sure the description of the file is clear so other scientists can interpret the file correctly.

**Note:** Not required for study visualization.