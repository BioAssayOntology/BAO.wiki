The use of an Ontology to formalize and organize knowledge of interest facilitates the inter-operability across application programs and systems.  Extremely useful, as well as, complex and time consuming to maintain.  

BioAssay Ontology (BAO) is regularly maintained with a defined process, which has dependencies on other applications (not identified) in the following diagram:

```mermaid
  flowchart TD;
      A[Github issue request: baogit-#]-->B[Identify baogit-# for the milestone];
      B-->C[Assign baogit-# to milestone];
      C-->D[Review BAO Dev release candidate];
      D-->E{Go or No-Go?};
      E--yes-->F[Backup BAO (DB & FS)];
      F-->G[Load BAO DB Prod];
      G-->H[Upload BAO FS bioassayontology.org];
      H-->I[Close baogit-#, milestone and tag the release];
      I-->J[Wait 24 hours for https://bioportal.bioontology.org/ontologies/BAO];
      E--no-->K[Troubleshoot];
      K-->C[Assign baogit-# to milestone and deadline];
      J-->L[BAO v##.##.##];
```


