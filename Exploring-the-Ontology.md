The structure of the ontology consists of and is decribed in the [Code Model Ontology](https://github.com/Mari-Wie/ArchCNL/wiki/Code-Model-Ontology) and the [Conformance Check Ontology](https://github.com/Mari-Wie/ArchCNL/wiki/Conformance-Check-Ontology).
This gives a good static overview of the ontology, but it does not show how the instantiated values of a created ontology look like.
For that, it can be beneficial to explore the created ontology.
This can be done via [Stardog Studio](https://stardog.studio/) (documentation [here](https://docs.stardog.com/stardog-applications/studio/)) and [Stardog Explorer](https://explorer.stardog.com/) (documentation [here](https://docs.stardog.com/stardog-applications/explorer/)).
In the following a short guide is given how to use these to explore the ArchCNL ontology.
Further information can be found in their respective documentations.

### Connecting to the database
In Stardog Studio you can connect to your ArchCNL ontology database after having executed an architecture check through the command line or the web-ui.
This can be done via the "Connect to Stardog" button at the top of the stardog studio page and then selecting "New Connection".
For the default ArchCNL database the following parameters should be used:  
User: admin  
Password: admin  
Endpoint: `http://localhost:5820`  
