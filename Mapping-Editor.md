# Mapping Editor

The mapping editor is used as a abstract base for the creation of the concepts and relations editors. 

Mappings consist of a when-part and a then-part. Die then-part applies when the statements from the when-part are fulfilled. The mappings of concepts and relations only differ in the then-part. The similarities are captured in the common super-class Mapping respectively MappingEditor. A mapping can have multiple or-connected blocks. Each block consists of and-connected triplets. A triplet represents an RDF-triple in the web-ui. The structure of the mapping model and the related UI building blocks depends strongly on the overarching domain model.

Each of these domain model objects has its own UI building block (e.g. VariableSelectionComponent for variables). The mapping editor is built from these building blocks.

This way the editor enforces conformance to the Apache Jena syntax of mappings. The insertion of domain objects in invalid places is prevented by a number of checks. As a result, all mappings that can be created with the mapping editor have valid syntax.

* [MappingEditorPresenter](https://github.com/Mari-Wie/ArchCNL/blob/master/web-ui/src/main/java/org/archcnl/ui/inputview/rulesormappingeditorview/mappingeditor/MappingEditorPresenter.java)
* [MappingEditorView](https://github.com/Mari-Wie/ArchCNL/blob/master/web-ui/src/main/java/org/archcnl/ui/inputview/rulesormappingeditorview/mappingeditor/MappingEditorView.java)

# Concept and Editor View
These extensions of the [MappingEditor](https://github.com/Mari-Wie/ArchCNL/wiki/Mapping-Editor/#mapping-editor) classes define how the specific editors are constructed and how to verify and get the results.

## Concept Editor
* [ConceptEditorPresenter](https://github.com/Mari-Wie/ArchCNL/blob/master/web-ui/src/main/java/org/archcnl/ui/inputview/rulesormappingeditorview/mappingeditor/concepteditor/ConceptEditorPresenter.java)
* [ConceptEditorView](https://github.com/Mari-Wie/ArchCNL/blob/master/web-ui/src/main/java/org/archcnl/ui/inputview/rulesormappingeditorview/mappingeditor/concepteditor/ConceptEditorView.java)
![image](https://user-images.githubusercontent.com/4548437/161052439-418de62a-57fe-43fd-8455-6cdf3087b2dc.png)


## Relation Editor
* [RelationEditorPresenter](https://github.com/Mari-Wie/ArchCNL/blob/master/web-ui/src/main/java/org/archcnl/ui/inputview/rulesormappingeditorview/mappingeditor/relationeditor/RelationEditorPresenter.java)
* [RelationEditorView](https://github.com/Mari-Wie/ArchCNL/blob/master/web-ui/src/main/java/org/archcnl/ui/inputview/rulesormappingeditorview/mappingeditor/relationeditor/RelationEditorView.java)
![image](https://user-images.githubusercontent.com/4548437/161052451-cffe0183-fdac-4969-ab85-4ae22b8a7257.png)
