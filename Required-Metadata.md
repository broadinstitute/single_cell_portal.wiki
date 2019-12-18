## SCP Metadata Convention - Required Metadata

metadata name | Type | Description
---- |:----:| :----:
CellID | string | unique identifier for each cell in the study
biosample_id | string | unique identifier for each sample in the study
donor_id | string | unique identifier for each biosample donor in the study
species | ontology | ontology identifier from [NCBItaxon] (https://www.ebi.ac.uk/ols/api/ontologies/ncbitaxon)
disease | ontology | ontology identifier from [MONDO] (https://www.ebi.ac.uk/ols/api/ontologies/mondo) [if no disease, current accepted proxy for "no disease" is "MONDO_0000001"
library_preparation_protocol | ontology | ontology identifier from [Experimental Factor ontology:RNA assay](https://www.ebi.ac.uk/ols/ontologies/efo/terms?short_form=EFO_0001457)
sex | controlled list | one of ["male", "female", "mixed", "unknown"]
is_living | controlled list | one of ["yes", "no", "unknown"]
sample_type | controlled list | one of ["cell line", "organoid", "direct from donor - fresh", "direct from donor - frozen", "cultured primary cells"]