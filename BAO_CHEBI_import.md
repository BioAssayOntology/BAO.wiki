stateDiagram-v2 
bao_complete.owl bao_complete.owl --> bao_core.owl 
bao_complete.owl --> bao_external.owl 
bao_core.owl --> bao_module_vocabularies.owl 
bao_module_vocabularies.owl --> bao_vocabulary_materialentity.owl [molecular entity (BAO_0003043)] 
bao_external.owl --> BAO_CHEBI_import.owl [molecular entity (CHEBI_23367)]

flowchart LR

A[Hard] -->|Text| B(Round)
B --> C{Decision}
C -->|One| D[Result 1]
C -->|Two| E[Result 2]