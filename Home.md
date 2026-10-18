# What is BAO?
The BioAssay Ontology (BAO) is a standardized vocabulary for describing bioassays and high-throughput screening (HTS) experiments, developed by the National Center for Biomedical Ontology. BAO provides a framework for representing the essential information about the design, execution, and results of an assay, including the target of the assay, the biological system being studied, the experimental conditions, and the measured outcomes.

# Goal
The goal of BAO is to facilitate data integration and interoperability between different bioassay databases and analysis tools. By providing a common language for describing assays and their results, BAO enables researchers to more easily compare and combine data from different sources, and to apply computational methods for analyzing large-scale datasets.

BAO is built on top of other existing ontologies, such as the Basic Formal Ontology (BFO) and the Ontology for Biomedical Investigations (OBI), and is compatible with other related ontologies, such as the Chemical Entities of Biological Interest (ChEBI) and the Gene Ontology (GO).

[https://rdcu.be/c5xRU](https://rdcu.be/c5xRU) 

# How to cite?  
```
The BioAssay Ontology (BAO). http://bioassayontology.org/ (year).
```

BioAssay Ontology Website:  [http://bioassayontology.org/](http://bioassayontology.org/)

NCBO BioPortal BioAssay Ontology (BAO):  [http://bioportal.bioontology.org/ontologies/BAO](http://bioportal.bioontology.org/ontologies/BAO)

##### This Wiki is intended to be a forum for collaborators and developers on the BAO project. 

##### It is designed specifically for the following purposes:
 
1. General summary and references for utilizing BAO, for example design pattern.
2. For the publication of intermediate results in advance of official milestones. 
3. For user scenario in order to discuss/refactor the design patterns for new classes and semantics.
4. For general information on the project as well as relevant links, educational resources and literature. 
5. For the specification and development of software tools pertaining to the BAO. 

It is our intention that the BAO Ontology Development Wiki be used in conjunction with other resources to promote a collaborative environment for the development of the BAO. As the BAO project evolves, this site will shift to being a general wiki about the project. Any material used should be referenced appropriately. 

# Materials and Methods

# 1 Physical foundational organization (modularization) of BAO files.
[BioAssay Ontology Files](https://github.com/BioAssayOntology/BAO/wiki/BioAssay-Ontology-Files)

**bao_complete.owl** is the assembly layer of a three-part modular ontology. It imports **bao_core.owl** (which holds all human-readable labels, definitions, synonyms, and the internal class hierarchy) and bao_external.owl, then adds the semantic glue: OWL restriction axioms that formally bind BAO assay classes to terms from external biomedical ontologies.

**Semantic axes**
Each BAO assay class is characterized along multiple axes via OWL someValuesFrom and allValuesFrom restrictions.

# 2 Curation and Version Release Process

## 2.1. [Data Curation and Template Utilization](https://github.com/BioAssayOntology/BAO/wiki/Data-Curation-and-Template-Utilization)
Bioassay Ontology is systematically curated using predefined templates. These templates served to standardize the information collected and ensure consistency across diverse content sources. The specific fields and structure of the templates were designed to capture critical details relevant to bioassays, including but not limited to, assay design, experimental conditions, and outcome measurements.

## 2.2. Development and Maintenance
The BioAssay Ontology (BAO) is a modular framework. Modifications and extensions to BAO were performed through a structured process encompassing several types of updates:
Term addition: New terms in BAO.
Term renaming: Existing terms can be renamed to improve clarity, precision, or adherence to ontological definition.
Synonyms: Synonyms were added to existing terms to facilitate broader accessibility and improve searchability, incorporating common alternative names or abbreviations.
Term definition: BAO term definition was meticulously researched and updated to ensure accuracy, unambiguity and interpretation.
Annotations: Relevant annotations, such as cross-references to external ontologies or explanatory notes, were added to enrich term descriptions.
Term movement: Terms were re-parented within the BAO hierarchy to reflect more accurate conceptual relationships.
Term Deprecation: Terms no longer deemed relevant or appropriate were deprecated, with clear indications for their replacement or obsolescence.
Each term modification, whether an addition, update, or deprecation, was uniquely identified either by its existing BAO identifier (BAO ID) or, for concepts originating from other established ontologies, by their respective external ontology identifiers.

## 2.3. Database Updates and Ontology File Generation
Curated content from the templates was used to update a central BAO database. This update process was automated through the use of custom-developed scripts. Following database updates, the ontology files were generated using OntoJog. OntoJog ensures the consistent and structured generation of ontology files in standard formats, BAO files and external Ontology files.

## 2.4. External Ontology Enrichment
To enrich the BAO with relevant concepts from other established ontological resources, external ontology files via OntoFox, which enable extraction and inclusion of terms and their associated properties from existing ontologies, facilitating efficient and standardized ontology reuse.

## 2.5. Quality Assurance and Quality Control (QA/QC)
Rigorously quality assurance and quality control (QA/QC) procedures were implemented to ensure the accuracy, consistency, and logical coherence of the generated ontology files. This process was primarily conducted using Protégé. QA/QC steps include:
Consistency checks
Logical reasoning
Manual review

## 2.6. Production Deployment and Version Control
Upon successful completion of the QA/QC procedures, the validated ontology files are updated in the production server, making them publicly accessible for wider use. Documentation and versioning of all ontology files, scripts, and related resources were meticulously controlled using a Git-based repository (GitHub). This ensured a complete historical record of all changes, facilitated collaborative development, and enabled easy access to previous versions of the ontology.

## 2.7. Support and User Feedback
Ongoing support and collection of user feedback are critical for the continuous improvement and broader adoption of BAO. We actively utilize GitHub as a central platform for issue tracking, feature requests, and contributions. Users are encouraged to report bugs, suggest enhancements, and submit requests via our dedicated GitHub repository located at https://github.com/BioAssayOntology/BAO.
Beyond GitHub, we are committed to fostering open communication with the wider domain community. Feedback received through channels of communications are regularly reviewed by the development team and prioritized for future releases and documentation updates. We aim to respond to all inquiries and feedback in a timely manner, ensuring that the resource remains relevant, robust, and responsive to the evolving needs of its users.

