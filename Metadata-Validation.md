Metadata Validation:
* Metadata names 
  * must exactly match name in metadata convention for ingest to query database
  * non-metadata convention names may only have alphanumeric characters or underscore
* Ontology terms must be corrected formatted (&lt;ontology name&gt;_&lt;numeric ID&gt; or &lt;ontology name&gt;:&lt;numeric ID&gt;) and exist in the expected metadata ontology, as validated through [EBI OLS](https://www.ebi.ac.uk/ols/index).
* Required ontology metadata must supply the human-readable label for the ontology ID and the ontology_label (&lt;metadata attribute&gt;__ontology_label &lt;- note the usage of double underscore) should exactly match the name as validated through [EBI OLS](https://www.ebi.ac.uk/ols/index)
* Enforcement of controlled list values
* Metadata provided must match their type declarations in the metadata convention.
