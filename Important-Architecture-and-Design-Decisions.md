---

# Template ADR

| Name | Brief Name |
|:--|:--| 
| Problem | Which problem was addressed? |
| Decision | What was the chosen solution? |
| Alternatives | Which alternative solutions were considered? |
| Arguments | Why was the solution chosen? |
| Risks | Are there possible risks or problems for the future? | 
| Related Decisions | Which other decisions are relevant? (use brief names) |
| Related Requirements | Which ISO QAs are related to this decision? |

---

# Architecture Decision Records (ADRs)

## General Architecture

| Name | Overall Architecture |
|:--|:--| 
| Problem | Switching ArchCNL's components (on/off/switching the implementation) should be easy. For instance, architecture rules may be extracted from a Wiki or other input parsers may be used/added.  |
| Decision | Use a plugin architecture. A small core module is used to select and execute the other components/modules. |
| Alternatives | - |
| Arguments | Switching individual plugins on/off is quite simple.  |
| Risks | It does not make sense to switch some components off. For instance, the architecture reasoning step is always required. |
| Related Decisions | Reusable Components, Passing Results |
| Related Requirements | Maintainability (esp. modularity of components), portability (esp. adaptability and replaceability) |

| Name | Reusable Components |
|:--|:--| 
| Problem | Some components are used by multiple other components. In a "strict" plugin architecture plugins are independent from each other and other components. However, this would lead to code duplicates, because (for instance) all object-oriented language parsers use the same "base" ontology to represent the code model. |
| Decision | Use a "soft" plugin architecture. Data structures and other components used by multiple modules/plugins are placed in separate modules. Related plugins use these modules. |
| Alternatives | "True"/"strict" plugin architecture, where the affected code is duplicated in each plugin.  |
| Arguments | Code duplication decreases maintainability. Some affected parts as the architecture-rule-to-OWL transformation or the creation of the code model ontology are substantial features of ArchCNL. A decrease in maintainability is not acceptable here. |
| Risks | Reusable components violate a "pure" plugin architecture. Thus, increasing their number may boost architecture erosion. |
| Related Decisions | Overall Architecture |
| Related Requirements | Maintainability |

| Name | Passing Results |
|:--|:--| 
| Problem | Plugins must receive their inputs from the core module and pass their results back to it. Especially affected are OWL ontologies and the parsed architecture rules, which are inputs/outputs of most plugins. Testing plugins individually must be possible, too. |
| Decision | Use Apache Jena's `Model` class to pass around ontologies and a common data structure to pass around architecture rules. |
| Alternatives | Write OWL ontologies and architecture rules to files, pass the file paths around. Plugins read/write these files. |
| Arguments | File I/O decreases performance and testability. While using Apache Jena in the plugins` interfaces couples ArchCNL closer to this library, all affected plugins were already using Apache Jena at the time of the decision. Thus, the dependency to Jena was not increased significantly. |
| Risks | Increased dependence on Apache Jena. |
| Related Decisions | Overall Architecture |
| Related Requirements | Performance, testability |

## CNL

| Name | CNL Framework |
|:--|:--| 
| Problem | The CNL requires a tokenizer, parser, generator, and other tools to be processed/transformed into an ontology. |
| Decision | Use the Xtext framework. Define the grammar in Xtext's format and generate most required "tools" automatically as Java classes. Write the generator/ontology transformer as a Java class using the generated classes. |
| Alternatives | 1) Implement all tools manually. 2) Use Xtext, generate Xtend files instead of Java files.  |
| Arguments | The effort of a manual implementation is too high (both initial implementation and maintenance). Defining the CNL as a grammar and generating the tools automatically reduces complexity and effort for modifying the CNL. Xtend has a high risk of losing its maintainers (see [here](https://github.com/eclipse/xtext/issues/1721)) Furthermore, using Xtend would add another programming language to ArchCNL and thus would increase the project's complexity. | 
| Risks | It is possible that Xtext may phase out in the future, as has a small community. | 
| Related Decisions | - |
| Related Requirements | Maintainability |

## Ontologies

| Name | Code Model/Ontology |
|:--|:--| 
| Problem | A code model is needed. |
| Decision | Use the FAMIX model as a base for object-oriented languages, adapt it as needed. |
| Alternatives | The "vanilla" FAMIX meta-model can represent the most common object-oriented languages. A more flexible (meta)-meta-model is the newer Famix model (note the difference in the spelling). |
| Arguments | Using a common code model enables architecture and mapping rules to apply to all languages represented via this model at the same time. Thus, "duplicate" rules are not needed. Additionally, the model's transformation to OWL can be implemented in a reusable component used by multiple different parsers. The FAMIX model cannot express language-specific features such as Java's annotations. Yet, these features are often of special importance for software architectures, e.g. Spring uses annotations to denote which HTTP/REST/... end-point is assigned to a given method in a controller. The Famix model is more a "meta-meta-model" and can also express language following other paradigms. Its concepts/elements are more abstract, thus increasing the effort to learn the model. Thus, writing architecture mapping rules would be even more complex than it is right now. Modifying FAMIX results in an adequate code model for object-oriented languages. For other, non-object-oriented languages, other code models (and "duplicate" rules) will be needed. |
| Risks | Adding more and more language-specific features to our code model increases its complexity and may lead to lots of special cases. |
| Related Decisions | (Reusable Components) |
| Related Requirements | Usability/learnability (of mapping rules and ArchCNL's output), maintainability (of parsers and the used models + ontologies) |


## Architecture Violations

| Name | ICV |
|:--|:--| 
| Problem | ArchCNL uses OWL _integrity constraint validation_ (ICV) to check whether the architecture rules are violated. If they are, further information on the violations must be extracted, this is called _proving_ the violation (e.g. which class/method/... violates which rule).
| Decision | (for the time being): continue using Stardog |
| Alternatives | **Stardog**: an ontology DB, ICV and proving are supported, drawback: DB I/O (uploading the ontology, downloading the results), installability (Stardog must be installed to run ArchCNL); **Apache Jena**: Jena offers  "validation" ([link](https://jena.apache.org/documentation/inference/#validation)) but it is currently unclear whether this satisfied our needs; advantage: no DB would be needed; **Own implementation**: how to implement ICV on usual OWL reasoners such as Apache Jena is explained in a paper (Tao, J., Sirin, E., Bao, J. and McGuinness, D., 2010, July. Integrity constraints in OWL. In Proceedings of the AAAI Conference on Artificial Intelligence (Vol. 24, No. 1).), a small prototype implementation was successful, advantage: no DB required, disadvantage: effort for development and maintenance  |
| Arguments | Stardog offers a free version which is suitable for our needs. Replacing Stardog has no priority at the moment. |
| Risks | Dependence on Stardog. |
| Related Decisions | - |
| Related Requirements | maintainability, performance, installability |


