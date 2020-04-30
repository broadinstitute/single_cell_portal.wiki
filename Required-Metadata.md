## SCP Metadata Convention - Required Metadata

Studies uploaded using the SCP Metadata convention must include the following required metadata:

Metadata Name | Type | Description
---- |:----:| :----:
Name | string | unique identifier for each cell in the study, must be first column in metadata file
biosample_id | string | unique identifier for each sample in the study
donor_id | string | unique identifier for each biosample donor in the study
species | ontology | ontology identifier from [NCBItaxon](https://www.ebi.ac.uk/ols/ontologies/ncbitaxon)
disease | ontology | ontology identifier from [MONDO](https://www.ebi.ac.uk/ols/ontologies/mondo) or [PATO](https://www.ebi.ac.uk/ols/ontologies/pato) (if no disease, use ontology ID PATO_0000461 "normal")
organ | ontology | ontology identifier from [Uberon](https://www.ebi.ac.uk/ols/ontologies/uberon)
library_preparation_protocol | ontology | ontology identifier from [Experimental Factor ontology:library preparation](https://www.ebi.ac.uk/ols/ontologies/efo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FOBI_0000711)
sex | controlled list (enum) | one of ["male", "female", "mixed", "unknown"]
biosample_type | controlled list (enum) | one of ["CellLine","DerivedType_Organoid","DerivedType_InVitroDifferentiated","DerivedType_InducedPluripotentStemCell","PrimaryBioSample","PrimaryBioSample_BodyFluid","PrimaryBioSample_CellFreeDNA","PrimaryBioSample_PrimaryCell","PrimaryBioSample_PrimaryCulture","PrimaryBioSample_Stool","PrimaryBioSample_Tissue"]  


Required ontology metadata must include corresponding ontology labels with column header &lt;ontology&gt;__ontology_label

Return to [Metadata Convention main page](https://github.com/broadinstitute/single_cell_portal/wiki/Metadata-Convention)