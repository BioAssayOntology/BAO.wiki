
```mermaid
stateDiagram-v2 
bao_complete.owl bao_complete.owl --> bao_core.owl 
bao_complete.owl --> bao_external.owl 
bao_core.owl --> bao_module_vocabularies.owl 
bao_module_vocabularies.owl --> bao_vocabulary_materialentity.owl[molecularentity(BAO_0003043)] 
bao_external.owl --> BAO_CHEBI_import.owl[molecularentity(CHEBI_23367)]

# OntoJog output
<img width="653" height="478" alt="Screenshot 2025-10-07 at 7 06 47 PM" src="https://github.com/user-attachments/assets/447c4a2d-4802-479c-aa66-ecd596421680" />
## manually add
http://purl.obolibrary.org/obo/CHEBI_33232 #application
includeAllChildren
http://purl.obolibrary.org/obo/CHEBI_24432 #biological role
includeAllChildren
http://purl.obolibrary.org/obo/CHEBI_51086 #chemical role
includeAllChildren
http://purl.obolibrary.org/obo/CHEBI_33281 #antimicrobial agent
includeAllChildren


http://purl.obolibrary.org/obo/CHEBI_16646
subClassOf http://www.bioassayontology.org/bao#BAO_0003111
http://purl.obolibrary.org/obo/CHEBI_33232 #application
subClassOf http://www.bioassayontology.org/bao#BAO_0002929
http://purl.obolibrary.org/obo/CHEBI_24432 #biological role
subClassOf http://www.bioassayontology.org/bao#BAO_0002929
http://purl.obolibrary.org/obo/CHEBI_51086 #chemical role
subClassOf http://www.bioassayontology.org/bao#BAO_0002929
<img width="641" height="556" alt="Screenshot 2025-10-07 at 7 08 35 PM" src="https://github.com/user-attachments/assets/8ed75df9-2bfe-45e6-8fb5-ccdf66d0d98b" />

#  OntoFox input:output

<img width="198" height="47" alt="Screenshot 2025-10-07 at 7 09 11 PM" src="https://github.com/user-attachments/assets/b449f10b-ca50-48ca-9588-45da31a9bf1d" />
