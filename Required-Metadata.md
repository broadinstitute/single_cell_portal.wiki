## SCP Metadata Convention - Required Metadata

Studies uploaded using the SCP Metadata convention must include the following required metadata:

metadata name | Type | Description
---- |:----:| :----:
CellID | string | unique identifier for each cell in the study
biosample_id | string | unique identifier for each sample in the study
donor_id | string | unique identifier for each biosample donor in the study
species | ontology | ontology identifier from [NCBItaxon](https://www.ebi.ac.uk/ols/ontologies/ncbitaxon)
disease | ontology | ontology identifier from [MONDO](https://www.ebi.ac.uk/ols/ontologies/mondo) (if no disease, current accepted proxy for "no disease" is "MONDO_0000001")
organ | ontology | ontology identifier from [Uberon](https://www.ebi.ac.uk/ols/https://www.ebi.ac.uk/ols/ontologies/uberon)
library_preparation_protocol | ontology | ontology identifier from [Experimental Factor ontology:RNA assay](https://www.ebi.ac.uk/ols/ontologies/efo/terms?short_form=EFO_0001457)
sex | controlled list (enum) | one of ["male", "female", "mixed", "unknown"]
is_living | controlled list (enum) | one of ["yes", "no", "unknown"]
sample_type | controlled list (enum) | one of ["cell line", "organoid", "direct from donor - fresh", "direct from donor - frozen", "cultured primary cells"]

Return to [Metadata Convention main page](https://github.com/broadinstitute/single_cell_portal/wiki/Metadata-Convention)