
Bioassay Ontology is systematically curated using predefined templates. 
These templates served to standardize the information collected and ensure consistency across diverse content sources. 
The specific fields and structure of the templates were designed to capture critical details relevant to bioassays, including but not limited to, assay design, experimental conditions, and outcome measurements.

The curation template, available as a spreadsheet, can be found at this [[link](https://github.com/BioAssayOntology/BAO/blob/master/BAOdev/curation_template/BAO%20curation%20template.xlsx)].

## Term addition: New terms in BAO.

Header | Description
-- | --
system generates BAO_ID | -
system find BAO_module | -
BAO_label | Brief term name
BAO_definition | Definition of the term
BAO_definition_source | Source of the definition
parent_BAO_ID | Location term where the new term belongs under the parent (BAO_ID)
parent_BAO_label | Location BAO_ID where the new term belongs under the parent (BAO_ID)



## Term renaming: Existing terms can be renamed to improve clarity, precision, or adherence to ontological definition.

Header | Description
-- | --
BAO_ID | BAO_ID cannot be deleted, to maintain the referential integrity to be valid.
previous_BAO_label | Previous brief human readable term.
new_BAO_label | Proposed brief human readable term.
justification | Justification for term rename.



## Synonyms: Synonyms were added to existing terms to facilitate broader accessibility and improve searchability, incorporating common alternative names or abbreviations.

Header | Description
-- | --
BAO_ID | BAO_ID cannot be deleted, to maintain the referential integrity to be valid.
BAO_label | Existing key BAO brief human readable term.
BAO_alternative_label | Alternative BAO brief human readable term.

The label of an ontology term is meant to be a clear, human-readable name for the concept, typically using the full, descriptive name. This makes the ontology more understandable to people who are not familiar with the acronyms.
The alternative terms field would be the correct place for the acronym and any other synonyms. This allows the term to be found by either its full name or its acronym, providing flexibility without sacrificing clarity in the main label.

## Term definition: BAO term definition was meticulously researched and updated to ensure accuracy, unambiguity and interpretation.

Header | Description
-- | --
BAO_ID | BAO_ID cannot be deleted, to maintain the referential integrity to be valid.
BAO_label | Existing key BAO brief human readable term.
BAO_definition | Definition of the term
BAO_definition_source | Source of the definition



## Annotations: Relevant annotations, such as cross-references to external ontologies or explanatory notes, were added to enrich term descriptions.

Header | Description
-- | --
BAO_ID | BAO_ID cannot be deleted, to maintain the referential integrity to be valid.
BAO_label | Existing key BAO brief human readable term.
BAO_property_label | See below table
BAO_property_type | See below table
BAO_value | See below table

BAO_property_label | BAO_property_type | Comment
-- | -- | --
hasXref | annotation_property | URL
rdfs:label | annotation_property | label
obo:deprecated | annotation_property | deprecation
subClassOf | rdf_property | subclass
rdfs:comment | annotation_property | comments (messy)
obo:IAO_0000118 | annotation_property | alternative term
obo:IAO_0000119 | annotation_property | definition source
obo:IAO_0000116 | annotation_property | editor note
submitted_by | annotation_property | submitted_by
obo:IAO_0000115 | annotation_property | textual definition



## Term movement: Terms were re-parented within the BAO hierarchy to reflect more accurate conceptual relationships.

Header | Description
-- | --
BAO_ID | BAO_ID cannot be deleted, to maintain the referential integrity to be valid.
BAO_label | Existing key BAO brief human readable term.
current_parent_BAO_ID | Current subclass of BAO_ID
current_parent_BAO_label | Current subclass of BAO_label
proposed_parent_BAO_ID | Proposed subclass of BAO_ID
proposed_parent_BAO_label | Proposed subclass of BAO_label



## Term Deprecation: Terms no longer deemed relevant or appropriate were deprecated, with clear indications for their replacement or obsolescence.

Header | Description
-- | --
BAO_ID | BAO_ID cannot be deleted, to maintain the referential integrity to be valid.
BAO_label | Existing key BAO brief human readable term.
justification to deprecate BAO ID or remove external ID | Comment

