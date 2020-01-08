###### Disclaimer: This document describes a portal feature that is under development and not yet available.

## Metadata Validation

Metadata files uploaded using the SCP Metadata convention are validated for the following properties:
* Metadata names 
  * must exactly match name in metadata convention for metadata to be added to the query database
  * non-metadata convention names may only have alphanumeric characters or underscore
* Ontology terms must
  * be correctly formatted ("&lt;ontology name&gt;_&lt;numeric ID&gt;" or "&lt;ontology name&gt;:&lt;numeric ID&gt;") 
    * example: MONDO_0000001 or MONDO:0000001
  * exist in the expected metadata ontology, validated through [EBI OLS](https://www.ebi.ac.uk/ols/index).
  * supply the human-readable label ontology label for the provided ontology ID, if the metadata is Required (&lt;metadata attribute&gt;__ontology_label &lt;- note the usage of double underscore) 
* Ontology labels must exactly match the label in [EBI OLS](https://www.ebi.ac.uk/ols/index)
* Metadata with controlled lists (type = enum) must match one of the enumerated values.
* Metadata provided must match their type declarations in the metadata convention.

Return to [Metadata Convention main page](https://github.com/broadinstitute/single_cell_portal/wiki/Metadata-Convention)