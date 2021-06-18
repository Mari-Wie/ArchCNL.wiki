# Overview

Transforming source code to an OWL ontology consists of two steps:

1. Visiting  the source files and modeling the relevant information.
2. Transforming the model into an OWL ontology.

Only the first step is language-dependent. The `owlify-famix` module offers the abstract class `FamixOntologyTransformer`, which applies the template method pattern for the first step. In order to create a new parser, extend this class and implement this method/the first step. The rest is handled by the abstract base class.
Its output ontology is described [on this page](https://github.com/Mari-Wie/ArchCNL/wiki/Code-Model-Ontology).

![](https://raw.githubusercontent.com/Mari-Wie/ArchCNL/master/doc/images/owlify-famix-uml.svg)

Parsers for object-oriented languages must model the code using the `Project` aggregate found in `owlify-famix`'s `codemodel` package.
This aggregate is build in a bottom-up manner (i.e. starting from local variables, moving over methods and classes to the entire project).
The visitor pattern is particularly useful (visit files, visit type definitions in each file, visit method definitions in each type, etc.).
When the code model is completed, call the `modelIn(FamixOntology)` method of your `Project`. The final ontology can then be retrieved via `FamixOntology.getFinalModel()`. The `java-parser` module can be usef for further reference. 

# owlify-famix

![](https://raw.githubusercontent.com/Mari-Wie/ArchCNL/master/doc/images/owlify-famix-overview.svg)

The two-step approach (step 1 and 2 in the diagram) and the type cache are needed for two reasons:

1. Types defined in the analyzed project have to be marked as internal. After the first step, every type which is not contained in the cache is known to be an external one. 
2. Each type must be represented by a single individual in the ontology. The mapping from fully-qualified type names to the respective individual is stored in the type cache.

# Design Decisions

The `owlify-famix` package was designed according to the following criteria:

- Reusability across parsers for different programming languages.
- (Unit) testability of the generation of each extracted famix component and its transformation to OWL.
- (Unit) testability of the model creation in language-dependent parsers.
- Understandability of the OWL transformation code.
- Modifiability of the generated OWL URIs, especially the ones of individuals.

The chosen aggregate structure attempts to reach these goals. The decomposition enables the creation of unit tests for the OWL-transformation and code extraction of every component. The model is aligned with typical language concepts, leading to a (rather) clear assignment of responsibilities. While the 
solution is designed for reusability, only the future can show whether this requirement has been met.

The last requirement is satisfied by applying the ["Ontology Enumeration Pattern"](https://github.com/Mari-Wie/ArchCNL/wiki/Writing-New-Parsers#ontology-enumeration-pattern). The implementation of this pattern is found in `FamixOntology`, which also contains the type cache and a few other helpers.

A further note on the cache: "Cache misses" are not expected to happen (this is checked via assertions). Thus, it should always be checked whether the cache contains the given type/attribute name before attempting to get the associated individual. 

# Potential and Known Problems/Limitations

See the **Code Model/Ontology** ADR provided [here](https://github.com/Mari-Wie/ArchCNL/wiki/Important-Architecture-and-Design-Decisions#ontologies).