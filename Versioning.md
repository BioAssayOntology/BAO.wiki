This versioning scheme is referred to as "Semantic Versioning" because it provides a clear and semantically meaningful way to convey the nature of changes and their impact on ontological systems. It helps developers, users, and maintainers of ontologies understand the implications of version updates, making it easier to manage and evolve ontologies while minimizing disruptions to existing systems.

# Given a version number MAJOR.MINOR.INCREMENT:

## **MAJOR Version (X.0.0): **
The major version number is the first number in the version string. It is incremented when there are significant, backward-incompatible changes in the ontology. In an ontology context, this would signify fundamental changes in the structure or semantics of the ontology, which would likely necessitate users to update their systems to accommodate these changes. These changes may include modifications to core concepts or relationships, changes in the underlying ontology logic, or any other change that could disrupt existing systems' compatibility.

## **MINOR Version (1.X.0):** 
The minor version number is the second number in the version string. It is incremented when new, backward-compatible features or changes are added to the ontology. In ontology development, these changes represent enhancements or additions to the ontology that do not break existing functionality. Users can safely update to this version without expecting any major disruptions. This may involve adding new concepts, relationships, or attributes to extend the ontology's capabilities.

## **INCREMENT Version (1.0.X):** 
The increment version number is the third number in the version string. It is incremented when backward-compatible updates or new, backward-compatible features or changes are added to the ontology. In the context of ontology, this could include minor updates or corrections, refining definitions, or adding more detailed attributes to existing concepts. These changes should not break existing functionality and can be adopted without significant concerns.



Reference
[Semantic Versioning](https://semver.org/)


