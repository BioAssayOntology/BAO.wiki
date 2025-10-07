
```mermaid
stateDiagram-v2 
bao_complete.owl bao_complete.owl --> bao_core.owl 
bao_complete.owl --> bao_external.owl 
bao_core.owl --> bao_module_vocabularies.owl 
bao_module_vocabularies.owl --> bao_vocabulary_materialentity.owl[molecularentity(BAO_0003043)] 
bao_external.owl --> BAO_CHEBI_import.owl[molecularentity(CHEBI_23367)]

[input/output](https://github.com/BioAssayOntology/BAO/wiki/ChEBI-input-output)