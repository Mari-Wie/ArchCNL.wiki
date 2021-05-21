# Overview

Transforming source code to an OWL ontology consists of two steps:

1. Visiting  the source files and modeling the relevant information.
2. Transforming the model into an OWL ontology.

Only the first step is language-dependent. The `owlify-famix` module offers an reusable implementation of the second step. 
Its output ontology is described [on this page](https://github.com/Mari-Wie/ArchCNL/wiki/Code-Model-Ontology).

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

# Design Decisions (Parsers)

The general process of each parser is supposed to be as follows:

# Potential and Known Problems/Limitations

## Famix

The FAMIX meta-model is only suited for the most common object oriented languages such as Java, C# or C++. Other languages are cannot be modeled appropriately. Moreover, most language-specific features cannot be modeled for Java, C#, etc., for instance Java's annotations. Currently, this has been solved by adding these language-specific features to the code model (e.g. `AnnotationInstance`).

The successor of FAMIX, Famix, addresses several of these shortcomings. It is something like a "meta meta model" which provides building blocks for language-specific meta models. Famix is designed to incorporate these meta models so they can be processed by the same tools.
However, its requirements are not completely adequate for ArchCNL. No "unified" meta model is needed because OWL is used for this purpose. 
Another problem is that the Famix is more abstract. Software architects would have to learn the meta model so that they can write mapping rules (reduced usability). Additionally, writing mapping rules addressing language-specific features makes only sense for components written in this language. For instance, a mapping rule saying that "a SpringService is a class that has the `@Service` annotation" will only apply to Java, not to C or SQL files. 

To summarize, both the "vanilla" Famix and FAMIX models are not really suited for ArchCNL's purpose. An adequate code model should model recurring elements (e.g. classes and methods) while necessary language-specific extensions should be also present. This can be developed incrementally while adding new parsers for some time. But eventually a problem will arise: The shared code model (the one from `owlify-famix`) will become more and more complex. While this problem is not present today (2021-05-06, only the Java parser exists), it must be kept in mind for the future. 

A second (but smaller) problem is the naming. When the code model diverges even more from the famix model, the `owlify-famix` module and its classes should be renamed.

### Current Solution

Adopt the core of the FAMIX model, then extend it as needed. Usability is considered a key requirement. Thus, the code model should be close to the modeled language.

More knowledge on the problem will be gained when new parsers are written. Therefore, delaying the decision may be benefical.

### References and some useful links:
- https://pavel-krivanek.github.io/famix/: Brief description of the shortcomings of FAMIX and a short introduction to Famix.