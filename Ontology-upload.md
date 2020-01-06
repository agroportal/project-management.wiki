
## Ontology upload generic workflow

For each resource in AgroPortal, two objects are created:

* Ontology: it is a semantic object that corresponds to the skeleton (or stub) for an ontology hosted on AgroPortal; it contains only a few metadata (e.g., name, acronym, group, etc.) about an ontology. For more details about the ontology object: http://data.agroportal.lirmm.fr/documentation#Ontology

* Submission: it is a semantic object that corresponds to the concrete version of an ontology hosted on AgroPortal; it contains most of the ontology metadata (version, description, homepage, publication, etc.). For one Ontology, there could be several Submissions. For more information about the submission object: http://data.agroportal.lirmm.fr/documentation#OntologySubmission

## Special cases

### Case of ontologies without English labels.
In AgroPortal, we consider English as the main language (i.e., English labels are used to display content as well as being indexed for search, annotator and recommender services). Multilingual ontologies (i.e., with labels in multiple languages) are parsed, but only the English content is explicitly used. Non-English monolingual ontologies are attached as “views” of the main ontology that is solely described with metadata (no content). For instance, the French Agroecology Knowledge Management ontology is only described in http://agroportal.lirmm.fr/ontologies/GECO with metadata but has attached a specific view with the real content in French http://agroportal.lirmm.fr/ontologies/GECO-FR.
