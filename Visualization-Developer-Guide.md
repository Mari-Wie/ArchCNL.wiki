# Arch2UML

Arch2UML is a component of the [web-ui](https://github.com/Mari-Wie/ArchCNL/tree/master/web-ui) project that allows the generation of UML class diagrams from architecture rules and mappings. Arch2UML produces a textual description of the diagrams in the syntax of [PlantUML](https://plantuml.com/en/). PlantUML is then used to render the diagram into an image from the description.
It can be accessed from the input side of the web interface. For more details on its usage, diagram semantics, and limitations refer to the [user guide](https://github.com/Mari-Wie/ArchCNL/wiki/Visualization--User-Guide).

This developer guide explains the decision to build the visualization upon PlantUML, lays out the steps in the translation process, and details how new concepts and relations can be added to the visualization.

## Why PlantUML?

The following ADRs document the reasoning behind going with PlantUML as a text-to-diagram tool as a base for the visualization.

| Name | Text-to-diagram tool|
|:--|:--| 
| Problem | Getting the layout of elements and connection within a diagram right is hard. Rendering the different elements increases the complexity even further. ArchCNL is not supposed to be a diagram tool but as part of the visualization pipeline, the border between the textual rules and mappings must be crossed. |
| Decision | Use a text-to-diagram tool. This way Arch2UML must not concern itself with the graphical details. Instead, its Arch2UMl's responsibility to generate a textual diagram description that can then be rendered by the text-to-diagram tool. |
| Alternatives | Avoiding the diagram rendering altogether by only writing a diagram file (e.g. in [XMI](https://www.omg.org/spec/XMI/) format) that can then be viewed with third-party applications. Alternatively, the diagram rendering could be built upon a simple graph framework that provides nodes and edges. This way an interactive diagram could be created. |
| Arguments | Building a UML visualization engine from the ground up is hard and not the focus of ArchCNL. Interactivity is nice but not mandatory. The web-ui of ArchCNL is supposed to become the all-in-one software architecture platform. This includes the communication of diagrams. They must be viewable within the web interface. Additionally, writing a textual diagram description is easy compared to rendering the diagram directly. A text-to-diagram tool allows ArchCNL to focus on its main objectives. |
| Risks | This introduces an additional dependency. Discontinuation of the diagram tool could impact the future of ArchCNL. |
| Related Decisions | PlantUML |
| Related Requirements | Maintainability, interoperability, UI aesthetics |

| Name | PlantUML |
|:--|:--| 
| Problem | A text-to-diagram tool needs to be chosen as the basis of the rule visualization. This choice decides the syntax to use in the textual diagram description and the aesthetics of the resulting diagrams. |
| Decision | PlantUML is chosen as the basis of Arch2UML |
| Alternatives | UMLGraph, TextUML |
| Arguments | PlantUML is the most well-known tool of its kind. This comes with the benefit of a better ecosystem around the tool, better documentation, and a longer expected lifetime of the project. The repositories of both UMLGraph and TextUML are rather inactive. TextUML is the least well-known of the three tools but offers the benefit of interoperability with other tools adhering to the Eclipse MDT/UML2 standard. All considered options are open-source and could be forked to ensure their survival. |
| Risks | The discontinuation of the new dependency could make a shift to a different tool necessary. |
| Related Decisions | - |
| Related Requirements | Interoperability, UI aesthetics |

## The translation process

The figure below shows the steps in the visualization pipeline for architecture rules or mappings. Both the visualization of rules and the visualization of mappings share many common steps. In order to prevent the coupling to PlantUML from being overly tight, most steps are done in the mapping domain. The translation to PlantUML-specific diagram elements happens only at the very end. 

Architecture rules differ greatly from the way mappings are built. However, Arch2UML visualizes them using the same building blocks. This is enabled by transforming the rule into a rule mapping. A rule mapping is simply a list of triplets, with the difference being that some of those triplets carry color information. They encode colored diagram elements or connections in the later diagram.

![steps](https://user-images.githubusercontent.com/49919484/207958869-465cc460-6a55-4b2b-8280-eaf977f44546.png)

The following gives an overview of the actions on each step of the visualization pipeline and where these actions are implemented in Arch2UML. First, the steps in the translation of concepts and relations are discussed. After that, the steps unique to the translation of rules are presented.

### Translation of architecture concepts or architecture relations

The visualization is initialized by calling one of the public methods of the _PlantUmlTransformer_. A string in PlantUML syntax is returned. This string contains the diagram description that can be rendered using PlantUML.

1. **Wrap mappings (only architecture relations)** This is a preprocessing step performed by the _MappingWrapper_. It enables the next step by wrapping the mapping of an architecture relation around itself.
2. **Flatten architecture relations** This step takes care of nested mappings with multiple variants. The mappings are dissolved and merged with the parent mapping. The _MappingFlattener_ is responsible for this process. This process will cause the number of variants in the parent mapping to be multiplied by the number of variants of each contained mapping. This can be seen in the image below. The original mapping on the top left only has one mapping variant but uses the _use_ architecture relation with its two mapping variants twice. In order to cover every possible combination of the mapping variants four variants are needed. However, after this process, the architecture relation _use_ must no longer be visualized directly as it was dissolved into its parent mapping.

![circularUse](https://user-images.githubusercontent.com/49919484/207977091-47d274ea-b49e-4635-89b6-c0d099aac179.png)

3. **Create concept element (only architecture concepts)** The concept element is the UML comment element carrying the name of an architecture concept it will later receive connections to all elements that form the concept in the respective mapping variants. This step is handled by the _ConceptVisualizer_.
4. **Create visualization variants** The _ConceptVisualizer_ or the _RelationVisualizer_ distribute their mapping variants on the classes responsible for their visualization (namely _ConceptVariant_ and _RelationVariant_). If there is more than one mapping variant, all visualization variants will surround their contents with a cloud shape.
5. **Use unique variables** The variables from the mappings are used to identify the different diagram elements (e.g. to add connections between them). This is only possible when variables are unique throughout the diagram. This is enabled in a top-down approach. If one visualization variant is responsible for a triplet with a duplicate variable, the variable is renamed using the _NamePicker_.
6. **Translate to diagram elements** This is a major step that is performed by the _MappingTranslator_. It transforms a list of triplets into a list of _PlantUmlParts_. A Part can either be a _PlantUmlConnection_ or a _PlantUmlBlock_. A block is a larger sub-structure that might contain connections on its own and can further be subdivided into _PlantUmlElement_. An element is a direct translation from a famix concept to a UML element. _ConceptVisualizer_ is also considered a _PlantUmlBlock_. This enables mapping diagrams to be recursively built on top of each other. A number of sub-steps are necessary to perform the translation:
    1. **Dissolve regex triplets** Triplet pairs like `(?class famix:hasName ?name) regex(?name, '.*Presenter')` are combined into `(?class famix:hasName '.*Presenter')` by the _TripletReducer_. This simplifies the later translation as it removes variables with string types like `?name`.
    2. **Merge inheritance triplets** Additionally, the _TripletReducer_ replaces inheritance triplets with the helper triplet `inheritsFrom`. `(inheritance rdf:type famix:Inheritance) (?inheritance famix:hasSubClass ?class) (?inheritance famix:hasSuperClass ?interface)` is merged to `(?class famix:inheritsFrom ?interface)`.
    3. **Infer variable types** The _VariableManager_ is used to find the possible dynamic types for all remaining variables. This feature has already been used to support the user in the [mapping editor](https://github.com/Mari-Wie/ArchCNL/wiki/Mapping-Editor) and the [custom query editor](https://github.com/Mari-Wie/ArchCNL/wiki/Query-Editors#custom-query-editor) by signaling inconsistent variable usages (see [here](https://github.com/Mari-Wie/ArchCNL/wiki/The-Type-Tracker:-Checking-of-Mapping-and-Query-Syntax)). It works by limiting the set of possible types incrementally after each occurrence of the variable in a triplet by accounting for the variable types allowed by the predicate of that triplet. After looking at all triplets the set of variable types that would allow using the variable like it was used in the mapping remains. One of those types is later chosen to represent the variable in the diagram.
    4. **Infer element colors** The later element color of each variable is chosen by picking the color of the first triplet containing the variable. The element will later be painted in this color.
    5. **Create diagram elements** Using the _ConceptMapper_ the fitting diagram element for each variable is created based on the inferred variable types. Each famix concept has a corresponding diagram element that inherits from _PlantUmlElement_ and defines the UML representation of this concept. When the variable type is a _CustomConcept_ a _ConceptVisualizer_ is used to recursively visualize its mapping.
    6. **Create property relationships** Each _PlantUmlElement_ defines a number of properties that can be set using the `setProperty()` method. The available properties are picked based on the famix ontology definition. For example the _FamixClass_ element has a property _hasName_ and _definesMethod_ among others. The triplet container is responsible for setting the properties based on the given triplets.
    7. **Create necessary parent elements** Some diagram elements like _Method_ can't be visualized on their own in the UML. They require a parent element (e.g. a class in this case). Each _PlantUmlElement_ knows if it requires a parent and how to create one using the `createRequiredParentsOrReturnSelf()` method. _ConceptVisualizer_ is a special case as it must initiate this process for all elements from its mapping.
    8. **Create connections between elements** In the final step of the translation _TripletContainer_ is used to create _PlantUmlConnection_ based on the non-property relations. The _PlantUmlConnection_ used defines the arrow type in the later diagram. The mapping between famix relations and connections is stored in _ElementConnection_.
7. **Generate diagram description** Each _PlantUmlPart_ defines the `buildPlantUmlCode()` method. The method returns the representation of the part itself and possible contained elements as a string in PlantUML syntax. All strings are combined and the start and end tags required by PlantUML are added.
8. **Render diagram** PlantUML is used to render a PNG file from the diagram description.

### Translation of architecture rules

> The process of turning an architecture rule into a rule mapping is complicated by the fact that the web-ui is currently missing a proper rule model. Once this is added steps 1 and 2 can be replaced.

1. **Identify rule type** The _RuleParser_ identifies the rule type of the given CNL-string by looking for a rule-type-specific regex match.
2. **Parse CNL-string** The rule is parsed and stored in lists of triplets for the subject and object or a _RulePredicate_ for the predicate of the rule. This requires a rather complicated algorithm as it must be capable of dealing with the recursive nature of the rule grammar. The _RuleParser_ provides default methods for parsing the common rule building blocks. However, rules might employ a slightly different process depending on their specific makeup. Each rule type has its own _RuleParser_  for this purpose. The conditional rule parser for example needs to take care of the second predicate and ensure that the first and second objects are equal.
3. **Create visualization variants** Each _RuleParser_ provides a factory method to create an instance of the corresponding _RuleVisualizer_. Rule subject, object, and predicate are then assembled in a way that communicates the meaning of the rule type. This includes creating possibly incomplete copies of them and coloring different parts. For this, the flexible _RuleVariant_ class is used.
4. **Aggregate rule mapping** Finally, the rule variants are transformed into lists of triplets that are in return combined into the rule mapping. The rule mapping then runs through the same steps as a normal mapping on its way to becoming a UML diagram.

## Adding support for new concepts and relations

This section describes how additional concepts and relations can be added to the visualization. This is necessary when the famix ontology receives additional members. In order to support their visualization two steps are necessary:

1. Add the concept or the relation to the list of supported elements, properties, or connections. For concepts, this is done in the _ConceptMapper_. Relations that describe properties must be added to the _ElementProperty_ enum, while all other relations need to be added to the _ElementConnection_ enum.
2. The UML representation of the concept or relation must be added. For concepts, a class inheriting from _PlantUmlElement_ must be created. This class must then be linked to the concept in the _ConceptMapper_. Similarly, a sub-class of _PlantUmlConnection_ must be linked to every connection relation in _ElementConnection_. Sometimes this might require introducing a new sub-class although often existing connection types can be reused. Properties are handled somewhat differently. An entry accepting the property must be added to every _PlantUmlElement_ that supports the new property relation. In the same place it must also be specified how the new property is integrated into the textual representation of the element.