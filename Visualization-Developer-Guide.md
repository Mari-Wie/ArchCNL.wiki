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

## Adding concepts and relations to the ontology

