The use of an Ontology to formalize and organize knowledge of interest facilitates the inter-operability across application programs and systems.  Extremely useful, as well as, complex and time consuming to maintain.  

BioAssay Ontology (BAO) is regularly maintained with a defined process, which has dependencies on other applications (not identified) in the following diagram:

```mermaid
  flowchart TD;
      A[a. Github issue request: baogit-#]-->B[b. Classify and assign baogit-#];
      B-->C[c. Assign baogit-# to milestone];
      C-->D[Review BAO Dev release candidate];
      D-->E{Go or No-Go?};
      E--yes-->F[Backup BAO DB FS];
      F-->G[Load BAO DB Prod];
      G-->H[Load BAO FS bioassayontology.org];
      H-->I[Close baogit-#, milestone and tag the release];
      I-->J[Wait 24 hours for https://bioportal.bioontology.org/ontologies/BAO];
      E--no-->K[Troubleshoot];
      K-->C;
      J-->L[BAO v##.##.##];
```
# a. Github issue request: baogit-#
Ontology request must be in [https://github.com/BioAssayOntology/BAO/issues](https://github.com/BioAssayOntology/BAO/issues)
# b. Classify and assign baogit-#
Issues must be assigned and classified using the following: [https://github.com/BioAssayOntology/BAO/labels](https://github.com/BioAssayOntology/BAO/labels)
# c. Assign baogit-# to milestone
Issues must be assigned a [https://github.com/BioAssayOntology/BAO/milestones](https://github.com/BioAssayOntology/BAO/milestones).
The milestone determines the freezing of the content and due date for the release.  The BAO version release is based on [semantic versioning](https://github.com/BioAssayOntology/BAO/wiki/Versioning).
# d. Development:  BAO release candidate
[needs thought to write out]
# e. Production:  BAO release version major.minor.patch
