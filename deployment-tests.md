Some GET tests on a deployment of the prototype on `mmisw.org/orr-ont`, with an initial import from the "ont" database:

Users:
* http://mmisw.org/orr-ont/api/v0/user
* http://mmisw.org/orr-ont/api/v0/user/orr

Organizations:
* http://mmisw.org/orr-ont/api/v0/org
* http://mmisw.org/orr-ont/api/v0/org/mmi
* http://mmisw.org/orr-ont/api/v0/org/mmi/members

Ontologies:
* http://mmisw.org/orr-ont/api/v0/ont
* http://mmisw.org/orr-ont/api/v0/ont?orgName=ioos
* http://mmisw.org/orr-ont/api/v0/ont?uri=http://mmisw.org/ont/mmi/device&format=jsonld
* http://mmisw.org/orr-ont/api/v0/ont?uri=http://mmisw.org/ont/mmi/device&format=rdf
* http://mmisw.org/orr-ont/api/v0/ont?uri=http://mmisw.org/ont/mmi/device&format=n3
* http://mmisw.org/orr-ont/api/v0/ont?uri=http://mmisw.org/ont/mmi/device&version=20101005T052358&format=n3

