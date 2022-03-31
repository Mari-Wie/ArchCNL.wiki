The mapping editor is used for the creation of concepts and relations. 

Mappings consist of a _when_-part and a _then_-part. Die _then_-part applies when the statements from the _when_-part are fulfilled. The mappings of concepts and relations only differ in the _then_-part. The similarities are captured in the common super-class Mapping respectively MappingEditor. A mapping can have multiple or-connected blocks. Each block consists of and-connected triplets. 
A triplet represents an RDF-triple in the web-ui. The structure of the mapping model and the related UI building blocks depends strongly on the overarching domain model.

Each of these domain model objects has its own UI building block (e.g. VariableSelectionComponent for variables). The mapping editor is built from these building blocks.

This way the editor enforces conformance to the Apache Jena syntax of mappings. The insertion of domain objects in invalid places is prevented by a number of checks. As a result, all mappings that can be created with the mapping editor have valid syntax.