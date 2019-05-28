# Overview

Before a [MM Coordinate Matrix file](https://math.nist.gov/MatrixMarket/formats.html#coord) (also known as a gene-barcode matrix, from [10x Genomics](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/output/matrices)) can be uploaded to the portal, it must be sorted by the order of the gene indices (values in the first column of the matrix).  Default output from 10X has the matrix sorted by the barcode indices (values in the second column).

## Reasoning

Due to the nature of how data is parsed and stored in the portal, parsing MM Coordinate Matrix files in their default order would necessitate reading the entire file into memory before writing data to the database.  For smaller files, this is fine, but as file sizes grow, this quickly becomes impossible due to memory constraints.  By changing the sort order, the portal is able to read the input matrix one line at a time, resulting in a faster, more efficient parse.  The gene-sorted matrix is still a valid MM Coordinate Matrix file, and can be read by any command line package used for reading and manipulating sparse matrices.

## Sorting your MM Coordinate Matrix file

We have provided a [Python script](https://raw.githubusercontent.com/broadinstitute/single_cell_portal/master/scripts/SortSparseMatrix.py) for sorting MM Coordinate Matrix files into the correct order for parsing in the portal.  To sort the matrix, download the script, and type the following on the command line:

`python3 SortSparseMatrix.py /path/to/your/unsorted/matrix.mtx`

This will create a new matrix with `gene_sorted-` appended to the beginning of the filename.  You can also run `python3 SortSparseMatrix.py -h` for usage help.