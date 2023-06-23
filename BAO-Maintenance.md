The use of an Ontology to formalize and organize knowledge of interest facilitates the inter-operability across application programs and systems.  Extremely useful, as well as, complex and time consuming to maintain.  

BioAssay Ontology (BAO) is regularly maintained with a defined process ([Release-Checklist](https://github.com/BioAssayOntology/BAO/wiki/Release-Checklist)), which has dependencies on other applications (not identified) in the following diagram:

```mermaid
  flowchart TD;
      A[a. Github issue request: baogit-#]-->B[b. Classify and assign baogit-#];
      B-->C[c. Assign baogit-# to milestone];
      C-->D[d. BAO Dev release candidate];
      D-->E{e. Go or No-Go?};
      E--yes-->F[Backup BAO DB FS];
      F-->G[d. BAO Prod release candidate];
      G-->H[Load BAO DB Prod];
      H-->I[Load BAO FS bioassayontology.org];
      I-->J[f. Close baogit-#, milestone and tag the release];
      J-->K[g. Wait 24 hours for https://bioportal.bioontology.org/ontologies/BAO];
      E--no-->L[Troubleshoot];
      L-->C;
      K-->M[BAO v##.##.##];
```
**a. Github issue request: baogit-#**<br>
Ontology request must be in [https://github.com/BioAssayOntology/BAO/issues](https://github.com/BioAssayOntology/BAO/issues)<br>
**b. Classify and assign baogit-#**<br>
Issues must be assigned and classified using the following: [https://github.com/BioAssayOntology/BAO/labels](https://github.com/BioAssayOntology/BAO/labels)<br>
**c. Assign baogit-# to milestone**<br>
Issues must be assigned a [https://github.com/BioAssayOntology/BAO/milestones](https://github.com/BioAssayOntology/BAO/milestones).
The milestone determines the freezing of the content and due date for the release.  The BAO version release is based on [semantic versioning](https://github.com/BioAssayOntology/BAO/wiki/Versioning).<br>
**d. Development:  BAO release candidate**<br>
Read private github repository BioAssayOntologoy/tools<br>
[Content quality assurance/control](https://github.com/BioAssayOntology/BAO/wiki/Quality-Assurance-Control) see comments on the issue.<br>
**e. Production:  BAO release version major.minor.patch**<br>
Read private github repository BioAssayOntologoy/tools<br>
**f. Close baogit-#, milestone and tag the release**<br>
Comment and close the bao github issue.<br>
Close the milestone.
Draft a tag release.<br>
**g. Wait 24 hours for https://bioportal.bioontology.org/ontologies/BAO**<br>
Every evening (around 5PM) [BioPortal](https://bioportal.bioontology.org/ontologies/BAO) checks the header of [bao_complete.owl](https://github.com/BioAssayOntology/BAO/blob/master/bao_complete.owl) to start the parser.  The process can take minutes to a day.  <br>