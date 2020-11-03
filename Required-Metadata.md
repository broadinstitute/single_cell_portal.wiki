## SCP Metadata Convention - Required Metadata

Studies uploaded using the SCP Metadata convention must include the following required metadata:




Metadata Name | Content | Description
---- |:----:| :----
NAME | string | unique identifier for each cell in the study, must be first column in metadata file
biosample_id | string | unique identifier for each sample in the study
donor_id | string | unique identifier for each biosample donor in the study
species | ontology | ontology identifier from [NCBItaxon](https://www.ebi.ac.uk/ols/ontologies/ncbitaxon)
species__ontology_label | ontology_label | ontology label from [NCBItaxon](https://www.ebi.ac.uk/ols/ontologies/ncbitaxon)
disease | ontology | ontology identifier from [MONDO](https://www.ebi.ac.uk/ols/ontologies/mondo) or [PATO](https://www.ebi.ac.uk/ols/ontologies/pato) (if no disease, use ontology ID "PATO_0000461")
disease__ontology_label | ontology_label | ontology label from [MONDO](https://www.ebi.ac.uk/ols/ontologies/mondo) or [PATO](https://www.ebi.ac.uk/ols/ontologies/pato) (if no disease, use ontology label "normal")
organ | ontology | ontology identifier from [Uberon](https://www.ebi.ac.uk/ols/ontologies/uberon)
organ__ontology_label | ontology_label | ontology label from [Uberon](https://www.ebi.ac.uk/ols/ontologies/uberon)
library_preparation_protocol | ontology | ontology identifier from [Experimental Factor ontology:library preparation](https://www.ebi.ac.uk/ols/ontologies/efo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FOBI_0000711)
library_preparation_protocol__ontology_label | ontology_label | ontology label from [Experimental Factor ontology:library preparation](https://www.ebi.ac.uk/ols/ontologies/efo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FOBI_0000711)
sex | controlled list (enum) | one of ["male", "female", "mixed", "unknown"]

Required ontology metadata must include corresponding ontology labels with column header &lt;ontology&gt;__ontology_label to enable validation.

Return to [Metadata Convention main page](https://github.com/broadinstitute/single_cell_portal/wiki/Metadata-Convention)