---

| Name | Brief Name |
|:--|:--| 
| Problem | Which problem was addressed? |
| Decision | What was the chosen solution? |
| Alternatives | Which alternative solutions were considered? |
| Arguments | Why was the solution chosen? |
| Related Decisions | Which other decisions are relevant? (use brief names) |
| Related Requirements | Which ISO QAs are related to this decision? |

---

| Name | Overall Architecture |
|:--|:--| 
| Problem | Switching ArchCNL's components (on/off/switching the implementation) should be easy. For instance, architecture rules may be extracted from a Wiki or other input parsers may be used/added.  |
| Decision | Use a plugin architecture. A small core module is used to select and execute the other components/modules. |
| Alternatives | - |
| Arguments | Switching individual plugins on/off is quite simple.  |
| Related Decisions | Reusable Components, Passing Results |
| Related Requirements | Maintainability (esp. modularity of components), portability (esp. adaptability and replaceability) |

| Name | Reusable Components |
|:--|:--| 
| Problem | Some components are used by multiple other components. In a "strict" plugin architecture plugins are independent from each other and other components. However, this would lead to code duplicates, because (for instance) all object-oriented language parsers use the same "base" ontology to represent the code model. |
| Decision | Use a "soft" plugin architecture. Data structures and other components used by multiple modules/plugins are placed in separate modules. Related plugins use these modules. |
| Alternatives | "True"/"strict" plugin architecture, where the affected code is duplicated in each plugin.  |
| Arguments | Code duplication decreases maintainability. Some affected parts as the architecture-rule-to-OWL transformation or the creation of the code model ontology are substantial features of ArchCNL. A decrease in maintainability is not acceptable here. |
| Related Decisions | Overall Architecture |
| Related Requirements | Maintainability |

| Name | Passing Results |
|:--|:--| 
| Problem | Plugins must receive their inputs from the core module and pass their results back to it. Especially affected are OWL ontologies and the parsed architecture rules, which are inputs/outputs of most plugins. Testing plugins individually must be possible, too. |
| Decision | Use Apache Jena's `Model` class to pass around ontologies and a common data structure to pass around architecture rules. |
| Alternatives | Write OWL ontologies and architecture rules to files, pass the file paths around. Plugins read/write these files. |
| Arguments | File I/O decreases performance and testability. While using Apache Jena in the plugins` interfaces couples ArchCNL closer to this library, all affected plugins were already using Apache Jena at the time of the decision. Thus, the dependency to Jena was not increased significantly. |
| Related Decisions | Overall Architecture |
| Related Requirements | Performance, testability |

| Name | ICV |
|:--|:--| 
| Problem | ArchCNL uses OWL _integrity constraint validation_ (ICV) to check whether the architecture rules are violated. If they are, further information on the violations must be extracted, this is called _proving_ the violation (e.g. which class/method/... violates which rule).
| Decision | (for the time being): continue using Stardog |
| Alternatives | **Stardog**: an ontology DB, ICV and proving are supported, drawback: DB I/O (uploading the ontology, downloading the results), installability (Stardog must be installed to run ArchCNL); **Apache Jena**: Jena offers  "validation" ([link](https://jena.apache.org/documentation/inference/#validation)) but it is currently unclear whether this satisfied our needs; advantage: no DB would be needed; **Own implementation**: how to implement ICV on usual OWL reasoners such as Apache Jena is explained in a paper (Tao, J., Sirin, E., Bao, J. and McGuinness, D., 2010, July. Integrity constraints in OWL. In Proceedings of the AAAI Conference on Artificial Intelligence (Vol. 24, No. 1).), a small prototype implementation was successful, advantage: no DB required, disadvantage: effort for development and maintenance  |
| Arguments | Stardog offers a free version which is suitable for our needs. Replacing Stardog has no priority at the moment. |
| Related Decisions | - |
| Related Requirements | maintainability, performance, installability |




