Given a version number MAJOR.MINOR.PATCH, increment the:

* **MAJOR Version** The major version is the first number in the version string (e.g., "X.0.0"). It is incremented when there are significant, backward-incompatible changes in the ontology. In the context of an ontology, this would imply fundamental changes in the structure or semantics of the ontology that would likely require users to update their systems to accommodate these changes.
* **MINOR Version** The minor version is the second number (e.g., "1.X.0"). It is incremented when new, backward-compatible features or changes are added to the ontology. 
* **PATCH** The patch version is the third number (e.g., "1.0.X"). It is incremented when backward-compatible bug fixes or minor updates are made to the ontology.  It is incremented when new, backward-compatible features or changes are added to the ontology. 

Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

https://semver.org/


In the context of an ontology, this could represent additions of new concepts, relationships, or attributes that do not break existing functionality but enhance the ontology's capabilities.