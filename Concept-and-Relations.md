# Concepts and Relations
An architecture rule like _Every Aggregate must resideIn a DomainRing_ consists of rule-specific parts like _Every_, _must_ and _a_ but also of parts to model some properties of the analyzed source code (here _Aggregate_, _resideIn_ and _DomainRing_) that must either be mapped directly in the source code parser or by use of a manually created mapping.

However, the semantics of nouns like _Aggregate_ or _DomainRing_ greatly differ from that of the verbs like _resideIn_. Pointing out this difference is a key design choice for the model and the interface of the web-ui module. The nouns are referred to as Concepts while the verbs are called Relations.

Concepts and Relations can also differ by the ontology they are defined in. This is modelled in the inheritance structure below the abstract classes Concept and Relation in the model of the web-ui. A concept from the famix ontology is represented by an object of a different class than a conformance concept like ArchitectureViolation.
A special case in the inheritance structure are CustomConcept und CustomRelation. These classes require a manual mapping to the represented architectural elements.
![image](https://user-images.githubusercontent.com/4548437/161063640-a5adca7b-9c0c-45b9-8c68-45c35c9b20ca.png)

# Managers
All predefined concepts and relations and the ones defined by the user are managed in the ConceptManager respectively the RelationManager. Instances of these classes are manages directly by the MainPresenter of the web-ui. This prevents the creation of duplicates and can be used to supply both the mapping and rule editors on the input side as well as the query editor in the output side with filtered lists of the available concepts and relations for both sides. For example an ConformanceConcept like ArchitectureViolation has no place in mappings and thus must be filtered. 

If a new default concept or default relation must be added, the managers are the intended place to for this.
Hierarchy management is mostly done in the [HierarchyManager](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/#hierarchy-domain-design) but the managers need to take care of adding and removing the Concepts and Relations to both themselves and the [HierarchyManager](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/#hierarchy-domain-design)