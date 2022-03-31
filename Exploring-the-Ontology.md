The structure of the ontology consists of and is described in the [Code Model Ontology](https://github.com/Mari-Wie/ArchCNL/wiki/Code-Model-Ontology) and the [Conformance Check Ontology](https://github.com/Mari-Wie/ArchCNL/wiki/Conformance-Check-Ontology).
This gives a good static overview of the ontology, but it does not show how the instantiated values of a created ontology look like.
For that, it can be beneficial to explore the created ontology.
This can be done via [Stardog Studio](https://stardog.studio/) (documentation [here](https://docs.stardog.com/stardog-applications/studio/)) and [Stardog Explorer](https://explorer.stardog.com/) (documentation [here](https://docs.stardog.com/stardog-applications/explorer/)).

Stardog Studio allows to query the ontology through SPARQL queries similar to the free text queries in the web-ui and offers some additional insights into the ontology.
More interesting however is Stardog Explorer in which the ontology database can be explored.
Stardog Explorer contains the whole ontology which consists of the static relationships but also instances of concepts and their relations to other concepts.
In the following a short guide is given how to use Stardog Explorer to explore the ArchCNL ontology.
Further information can be found in their respective documentations.

### Exploring the database with Stardog Explorer
First you have to open the [website](https://explorer.stardog.com/) and connect to your ontology database.
Your created database should be availabe after having executed an architecture check through the command line or the web-ui.
For the default ArchCNL database the following parameters should be used:  
User: admin  
Password: admin  
Endpoint: `http://localhost:5820`  
Hitting "Search" with an empty search bar brings up a list of all concepts present in the database.
Selecting one now allows you to explore its static relations and its instances and their relations.
This can be used to better understand the ontology, especially when creating/trying to understand mappings or make changes to the ontology.
