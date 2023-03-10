The use of an Ontology to formalize and organize knowledge of interest facilitates the inter-operability across application programs across systems.  Extremely useful, as well as, complex and time consuming to maintain.  BioAssay Ontology is regularly updated with a defined maintenance process, which has dependencies on other applications.

```mermaid
  flowchart TD;
      A[User request: baogit-#]-->B[Identify baogit-# for the milestone];
      B-->C[Assign baogit-# to milestone and deadline];
      C-->D[Review BAO Dev release (QA/QC)];
      D-->E{Change Control: Go/No-Go?};
      E--yes-->F[Backup BAO DB];
      F-->G[BAO Prod];
      G-->H[Upload into http://bioassayontology.org/];
      H-->I[Close baogit-#, milestone and tag the release];
      I-->J[Wait 24 hours for https://bioportal.bioontology.org/ontologies/BAO];
      E--no-->C;
      J-->K[BAO v##.##.##];
```


