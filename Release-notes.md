# Release 1.0 beta - July 2015
### Release 1.0 announced in January 2016.

**AgroPortal 1.0 beta released - a portal for ontology in agronomy and plant sciences**

We are pleased to announce the first release of the AgroPortal: http://agroportal.lirmm.fr/

**AgroPortal is an ontology repository dedicated to the agronomic and plant domains.** The platform reuses the NCBO BioPortal infrastructure and customizes it. As of today, it includes 38 ontologies which come mainly from external users, NCBO BioPortal, or driving agronomic use-cases including :
 
1. **IBC Rice Genomics & AgroLD project**: rice data integration & linked RDF data from a variety of plant resources and ontologies (contact: P. Larmande)

2. **RDA Wheat Data Interoperability working group**: a common framework for describing, representing, linking and publishing wheat data with respect to open standards (contact: E. Dzalé-Yeumo)

3. **INRA Linked Open Vocabularies**: vocabularies produced or co-produced by INRA scientists (contacts: E. Dzalé-Yeumo & S. Aubin)

4. **The Crop Ontology project**: a set of ontologies developed to compile validated concepts/relations on anatomy, structure and phenotype of Crops. (contacts: E. Arnaud & M-A. Laporte)

As the original BioPortal the platform enables to:
* Store ontology metadata
* Search within ontologies
* Store and retrieve mappings between ontologies
* Visualize ontology content
* Comment about ontologies, concepts and mappings
* Annotate text data with ontology concepts
* Get a recommendation about which ontology use for a text corpus or set of keywords
* Store projects which use ontologies
And many other features!!

We are currently working on new features, that will be announced regularly.

The content of the platform is accessible via REST API and SPARQL endpoint:
* http://data.agroportal.lirmm.fr/documentation 
* http://sparql.agroportal.lirmm.fr/test/

The  main objective of the AgroPortal project is to enable straightforward use of agronomic related ontologies, avoiding data managers and researchers the burden to deal with  complex  knowledge  engineering  issues. We want to offer a “one-stop-shop” for ontologies that will arise awareness, avoid duplicated efforts, and foster adoption of common practices. The AgroPortal  project  will specifically pay attention to **respect the requirements of the agronomic/plant community**. So your feedbacks are welcome! 

AgroPortal is the result of a collaboration between: LIRMM, INRA, IRD, Bioversity International, CIRAD and of course the National Center for Biomedical Ontologies (NCBO) @ Stanford Univ. The project acknowledge the support of: French ANR, Univ. of Montpellier, CNRS, IBC of Montpellier, NUMEV.

Please, refer to the project with: 

_Clement Jonquet, Esther Dzalé-Yeumo, Elizabeth Arnaud & Pierre Larmande. AgroPortal : a proposition for ontology-based services in the agronomic domain, In 3ème atelier INtégration de sources/masses de données hétérogènes et Ontologies, dans le domaine des sciences du VIVant et de l’Environnement, IN-OVIVE'15. Rennes, France, June 2015. pp. 5. _
http://www.lirmm.fr/~jonquet/publications/documents/Article_InOvive2015_AgroPortal.pdf

Please try out or contact us at agroportal-support@lirmm.fr 

Information: AgroPortal was presented at the PAG meeting in San Diego January 9th and 11th (https://pag.confex.com/pag/xxiv/meetingapp.cgi/Paper/21605). 

# Release 1.1 - December 2016

Silent release (features included in 1.2).

# Release 1.2 - September 2016
Tag: vAgro0.1.1 

We are pleased to announce the 1.2 release of the AgroPortal: http://agroportal.lirmm.fr/

**AgroPortal is an ontology repository dedicated to the agronomy.** The platform reuses the NCBO BioPortal infrastructure and customizes it. As of today, it includes 56 ontologies (4 private ones) about multiple aspect of agricultural data: technologies, breeding, food, plant phenotypes and traits, anatomy, etc. Those ontologies have been uploaded in collaboration with several driving use cases including: INRA’s vocabularies, the Crop Ontology project, the AgroLD project, the RDA Wheat Data Interoperability WG and more recently the FAO VEST Registry.

Among the new content of this release we include:
* 18 new ontologies
* New categories for ontologies
* We have enabled specific “slice of AgroPortal” for each group of ontologies: crop, lovinra, agrold, wheat e.g., 
** http://wheat.agroportal.lirmm.fr/ allows to see/use only the ontologies selected by the RDA Wheat Data Interoperability WG;
**http://crop.agroportal.lirmm.fr/ allows to see/use only the ontologies developped within the Crop Ontology project.

Among the new feature of this release (and 2.1) we include:

* We have enabled the storing of:
** **Interportal mappings**: between an ontology within AgroPortal and an ontology in another portal appliance (typically the NCBO BioPortal itself). 
** **External mappings**: between an ontology within AgroPortal and any other  ontology/vocabulary  for which URIs are available.
** For instance: http://agroportal.lirmm.fr/ontologies/CO_715?p=classes&conceptid=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FCO_715_0000165#mappings
* M**ultiple relation mappings** i.e., the possibility to tag a mapping with multiple semantic web properties such as skos:exactMatch, gold:translation, etc.
* **Annotations scoring** Annotations returned by the AgroPortal Annotator are now scored based (mainly) on frequencies. See [PDF] for details.
* Annotation **RDF outputs using the Annotation Ontology**. See [PDF] for details.
* A **new model for ontology metadata**. We have reviewed 350 properties from the most standard and relevant vocabularies out-there (21 totals) to describe metadata for ontologies (such as Dublin Core, OMV, DCAT, VOID, etc.) and selected 124 properties implemented in AgroPortal. Now, when an ontology is uploaded, metadata is directly extracted from the original file and used to populate the model. The current metadata appears on each ontology page e.g., http://agroportal.lirmm.fr/ontologies/BIOREFINERY. We are currently working on adding metadata to current ontologies and new visualization inside the portal. This work is still in progress if interested contact me.

In addition, we are pleased to announce the released of **the VEST/AgroPortal unique map of standards**, as the result of our collaboration with FAO within GODAN Action: http://vest.agrisemantics.org/ 
Every ontologies hosted in AgroPortal will automatically be included into the unique map.

AgroPortal is the result of a collaboration between: LIRMM, INRA, IRD, Bioversity International, CIRAD, FAO and the NCBO.  The project acknowledge the support of: French ANR (grant ANR-12-JS02-01001), Univ. of Montpellier, CNRS, IBC of Montpellier (grant ANR-11-BINF-0002), the NUMEV Labex (grant ANR-10-LABX-20), the EU H2020 Marie Skłodowska-Curie program (grant 701771).

Please, refer to the project with: 

Clément Jonquet, Anne Toulet, Elizabeth Arnaud, Sophie Aubin, Esther Dzalé-Yeumo, Vincent Emonet, John Graybeal, Mark A. Musen, Cyril Pommier & Pierre Larmande. **Reusing the NCBO BioPortal technology for agronomy to build AgroPortal**, In _7th International Conference on Biomedical Ontologies, ICBO'16, Demo Session._ Corvallis, Oregon, USA, August 2016. (D203), pp. 3.

Please try out or contact us at agroportal-support@lirmm.fr 

AgroPortal release notes: https://github.com/agroportal/documentation/wiki/Release-notes 

Information: AgroPortal was presented last week at the GODAN Summit in New York City: http://summit.godan.info/   
