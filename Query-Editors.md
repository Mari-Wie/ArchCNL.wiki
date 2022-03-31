There is a need to support the user during the creation of database queries. The idea is that this way the need to know the query language SPARQL can be greatly reduced or even removed. The CustomQueryEditor is implemented for this purpose.
All queries created with one of the two query editors can be saved to an ADOC file or "pinned" to the SideBar so that multiple queries can be opened at once in the OutputView.

### Custom Query Editor

The CustomQueryEditor enables the creation of SPARQL queries without prior knowledge of the query language. This is achieved by making the user construct the query from predefined building blocks in a fixed structure. The system then transforms this into an executable SPARQL query by the use of the Query class.

Like in SPARQL queries consist of a Select-part and a Where-part. The creation of queries resembles the creation of mappings as both are based on RDF triples. This allows the large-scale reuse of UI components originally created for the mapping editor.

However, in the current state, the CustomQueryEditor does not support all features of SPARQL queries. For example, triples can not be marked as optional. An experienced user might want to use these options. To enable him to do so without leaving the application we provide the FreeTextQueryEditor for such use cases.

### Free Text Query Editor

In this editor, queries can be created in a simple text editor without any support from the system. But it is possible to import the default query or the query currently used in the CustomQueryEditor as a starting point. This way for example SPARQL prefixes are already defined to shorten the namespaces.