# Overview

Before a [coordinate matrix](https://math.nist.gov/MatrixMarket/formats.html#coord) (also known as a gene-barcode matrix, from [10X Genomics](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/output/matrices)) can be uploaded to the Single Cell Portal, it must be sorted by the order of the gene indices (values in the first column of the matrix).  Default output from 10X has the matrix sorted by the barcode indices (values in the second column).

## Reasoning

Due to the nature of how data is parsed and stored in the Single Cell Portal, parsing coordinate matrices in their default order would necessitate reading the entire file into memory before writing data to the database.  For smaller files, this is fine, but as file sizes grow, this quickly becomes impossible due to memory constraints.  By changing the sort order, the Single Cell Portal is able to read the input matrix one line at a time, resulting in a faster, more efficient parse.  The gene-sorted matrix is still a valid coordinate matrix, and can be read by any command line package used for reading and manipulating sparse matrices.

## Sorting your coordinate matrix

We have provided a [Python script](https://raw.githubusercontent.com/broadinstitute/single_cell_portal/master/scripts/SortSparseMatrix.py) for sorting coordinate matrices into the correct order for parsing in the Single Cell Portal.  To sort the matrix, download the script, and type the following on the command line:

`python3 SortSparseMatrix.py /path/to/your/unsorted/matrix.mtx`

This will create a new matrix with `gene_sorted-` appended to the beginning of the filename.  You can also run `python3 SortSparseMatrix.py -h` for usage help.

## Requirements

`SortSparseMatrix.py` requires [Python 3](https://www.python.org/downloads/) and the `[pandas](https://pandas.pydata.org/)` library.