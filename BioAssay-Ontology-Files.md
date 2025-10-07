# BAO Maintenance High Level Diagram:
```mermaid
graph TD;

    A[Content_file]-->|Load| B(BAO_DB);
    B(BAO_DB)-->OntoJog;
    OntoJog-->new_template;
    new_template-->OntoJog;
    OntoJog-->|Generate| C(OntoJog Files);
    C(OntoJog Files)-->BAO_vocabulary_owlfiles;
    C(OntoJog Files)-->BAO_external_txtfiles;
    BAO_vocabulary_owlfiles-->Loadowlfiles;    
    BAO_external_txtfiles-->OntoFox;
    OntoFox-->|Ontology depency| BAO_external_owlfiles;
    BAO_external_owlfiles-->Loadowlfiles;   
    Loadowlfiles --> D{QA/QC}
    D-->|Fail| A
    D-->|Pass| Productionserver;
    Productionserver-->Protege;
    Productionserver-->BioPortal;
```

# BioAssay Ontology Files

## [bao_complete_merged.owl](https://github.com/BioAssayOntology/BAO/wiki/bao_complete_merged.owl) 
All modules are merged into one big owl file.  Click [here](https://github.com/BioAssayOntology/BAO/wiki/bao_complete_merged.owl) for step by step instructions.

***
# Upper Files
```mermaid
graph TD;
    bao_complete.owl-->bao_core.owl;
    bao_complete.owl-->bao_external.owl;
    bao_core.owl-->bao_module_vocabularies.owl;
    bao_module_vocabularies.owl-->bao_module_biology.owl;
    bao_module_vocabularies.owl-->bao_vocabulary_biology.owl;
    bao_module_vocabularies.owl-->bao_vocabulary_function.owl;
    bao_module_vocabularies.owl-->bao_vocabulary_phenotype.owl;
    bao_module_vocabularies.owl-->|many| bao_vocabulary_*.owl;
    bao_module_vocabularies.owl-->|many| bao_module_*.owl;
    bao_module_vocabularies.owl-->bao_vocabulary_properties.owl;
    bao_vocabulary_properties.owl-->bao_metadata.owl;
    bao_module_biology.owl-->bao_vocabulary_biology.owl;
    bao_module_biology.owl-->bao_vocabulary_function.owl;
    bao_module_biology.owl-->bao_vocabulary_phenotype.owl;
    bao_external.owl-->|many| BAO_*_import.owl;
```


    bao_module_vocabularies.owl-->bao_module_*.owl(Round);
## [bao_complete.owl](https://github.com/BioAssayOntology/BAO/blob/master/bao_complete.owl)
- [x] template:  [bao_complete.owl](https://github.com/BioAssayOntology/tools/blob/main/OntoJOG/templates/bao_complete.owl)
* bao_complete.owl generated using OntoJog
* header is in the template, but the date must be edited manually

## [bao_core](https://github.com/BioAssayOntology/BAO/blob/master/bao_core.owl)
- [x] template:  [(https://github.com/BioAssayOntology/tools/blob/main/OntoJOG/templates/bao_core.owl)

## bao_module_vocabularies.owl
| bao_module_*.owl | comment | bao_vocabulary_*.owl | comment |
|---|---|---|---|
| bao_module_biology.owl | assay biology component | bao_vocabulary_assay.owl | |
| bao_module_properties.owl | | bao_vocabulary_assaykit.owl | |
| bao_module_vocabularies.owl | | bao_vocabulary_computational.owl | |
| | | bao_vocabulary_detection.owl | |
| | | bao_vocabulary_format.owl | |
| | | bao_vocabulary_instrument.owl | |
| | | bao_vocabulary_materialentity.owl | |
| | | bao_vocabulary_method.owl | |
| | | bao_vocabulary_organization.owl | |
| | | bao_vocabulary_people.owl | |
| | | bao_vocabulary_phenotype.owl | |
| | | bao/bao_vocabulary_quality.owl | |
| | | bao_vocabulary_result.owl | |
| | | bao_vocabulary_role.owl | |
| | | bao_vocabulary_screenedentity.owl | |
| | | bao_vocabulary_software.owl | |
| | | bao_vocabulary_unit.owl | |

## bao_vocabulary_assay.owl
* bao_vocabulary_assay.owl generated using OntoJog
## bao_vocabulary_assaykit.owl
## bao_vocabulary_biology
## bao_vocabulary_computational
## bao_vocabulary_detection
## bao_vocabulary_format
## bao_vocabulary_function
## bao_vocabulary_instrument
## bao_vocabulary_materialentity
## bao_vocabulary_method
## bao_vocabulary_organization
## bao_vocabulary_people
## bao_vocabulary_phenotype
## bao_vocabulary_properties
## bao_vocabulary_quality
## bao_vocabulary_result
## bao_vocabulary_ro
## bao_vocabulary_role
## bao_vocabulary_screenedentity
## bao_vocabulary_software
## bao_vocabulary_unit
### bao_vocabulary_method.owl
* bao_vocabulary_method.owl generated using OntoJog


## bao_external.owl
| BAO_*_import.owl| |
|---| --- |
| [BAO_CHEBI_import](https://github.com/BioAssayOntology/BAO/blob/master/external/BAO_CHEBI_import.owl) | size 2.4MB, last modify 12/16/2020, template:  [external_CHEBI.owl](https://github.com/BioAssayOntology/tools/blob/main/OntoJOG/templates/external_CHEBI.owl)|
| BAO_CLO_import | size 148.2KB, last modify 12/16/2020 From OntoJog the output is uploaded into OntoFox to convert into owl. template:  [external_CLO.owl](https://github.com/BioAssayOntology/tools/blob/main/OntoJOG/templates/external_CLO.owl)|

## BAO_CHEBI_import

stateDiagram-v2
bao_complete.owl
bao_complete.owl --> bao_core.owl
bao_complete.owl --> bao_external.owl
bao_core.owl --> bao_module_vocabularies.owl
bao_module_vocabularies.owl --> bao_vocabulary_materialentity.owl [molecular entity (BAO_0003043)]
bao_external.owl --> BAO_CHEBI_import.owl [molecular entity (CHEBI_23367)]

## BAO_DOID_import
## BAO_EFO_import
## BAO_GO_import
## BAO_NCBITaxon_import
## BAO_NCIT_import
## BAO_PATO_import
## BAO_UBERON_import
## BAO_UO_import



## bao_metadata
