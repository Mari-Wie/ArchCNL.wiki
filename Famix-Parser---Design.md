# Overview

One of ArchCNL's main tasks is to transform a software project into an OWL ontology. The famix meta-model serves as a foundation for this code model. However, there are some extensions and small modifications. 

The code model is mostly language independent. Thus, the transformation can be split into two phases:

1. Visiting  the source files and modelling their contents in the "famix" model.
2. Transforming the model into an OWL ontology.

Only the first phase is depends on the programming language of the source files. Thus, the second step is implemented in its own module (`owlify-famix`). It provides classes for the relevant famix model elements (in the `codemodel` package). Parsers for a specific language are supposed to model analyzed project with these classes. The classes form an aggregate and provide `modeling` methods. Simply call the `model` method on the aggregate's root to obtain the corresponding ontology.

The first step must be implemented by a language-specific parser. These parses should use the `owlify-famix` module for the OWL transformation (code reuse, SRP).

# Design Decisions (`owlify-famix`)

The `owlify-famix` package was designed according to the following criteria:

- Reusability across parsers for different programming languages.
- (Unit) testability of the generation of each extracted famix component and its transformation to OWL.
- Understandability of the OWL transformation code.
- Modifiability of the generated OWL URIs, especially the ones of individuals.

It has been attempted to reach these goals with an "aggregate" structure of classes which correspond to famix model elements (the future will show whether this attempt was successful). In essence, there is a top-level `Project` class which represents the analyzed project. It consists of several `SourceFile`s. Each `SourceFile` defines a `DefinedType` (e.g. a `ClassOrInterface` or an `Enumeration`), which defines `Method`s, `Field`s, and so on. Types, methods, etc. can have `Modifier`s and `AnnotationInstance`s ...

## TODO: FIGURE OF AN EXAMPLE HIERARCHY (UML OBJECT DIAGRAM?)

## TODO: UML CLASS DIAGRAM OF THE CODE MODEL CLASSES

Each class contains the data relevant for the ontology, e.g. the modeled components name. Moreover, they provide a "model" method, which takes a `FamixOntology` as a parameter (some classes require one or two other parameters, e.g. the parent component's name). This method is responsible for transforming the associated model element in the ontology. "Model" methods of child elements are called recursively. For instance, the "model" method of a `Modifier` will only create OWL statements describing a particular modifier while the "model" method of a `SourceFile` will add OWL statements describing the entire file with all types, namespaces, imports, methods, etc.

This creates a rather clear assignment of responsibilities and separates the transformation of each famix model element into OWL. Additionally, the OWL library is hidden to the clients. Complying with the SRP also benefits unit testability and modifiability.
Testability is further improved by separating the modeling and OWL-transformation phases, as each phase can be tested on its own.
Hopefully, the provided classes are adequate for different programming languages. Limited reusability is currently seen as a possible problem.

## OWL-Transformation Process

The transformation of the model element aggregate to an OWL ontology consists of two separate steps:

1. **Type resolution**: An OWL individual is created for each type and annotation attribute defined in the project. They are stored in caches (see below). This must be done so that 
  - it is known which types, annotation and annotation attributes are defined in the project and which are external ones (the ontology stores more information on internal ones),
  . duplicate individuals are prevented, and
  - the created individual can be accessed in the second step (e.g. for inheritance relationships, etc. which might be visited before the actual declaration of the super type).
2. **Actual modeling**: All other elements are described in the ontology. Every type, annotation or annotation attribute which is not present in the caches is assumed to be an external one. In this step, the individuals created in the first step (as well as all other created individuals) are connected with OWL properties. 

## `FamixOntology`

The class `FamixOntology` is used to create and store the OWL code model. It provides methods for retrieving the properties and creating individuals for the ontology classes defined in the "base" ontology (`famix.owl`). These properties and ontology classes can be accessed via enumerations nested into `FamixOntology`. The names of these enumerations' members match the corresponding URIs in the base ontology (minus the prefix). The enumerations provided methods to get the URI as a string, to generate a new name for an individual, etc. (see javadoc). Thus, created individuals are named consistently and the set of available ontology classes/properties is limited to the enumerations members.

`FamixOntology` itself consists of four elements and provided access to them via getters. They have been "summarized" in `FamixOntology` because they frequently appear together in the "model" methods' parameter lists. 

1. Code model: The Jena API model/ontology in which the code elements are described. The different "model" methods work directly on this model. The alternative (hiding the ontology in its own class which provides modeling methods for each element) has been used by a past implementation and was disregarded. It resulted in a large and complex ontology class with rather unclear dependencies between the different methods. While some methods were independent from each other (e.g. modeling an annotation declaration and an import statement) other methods were heavily interconnected (e.g. modifiers and annotation instances are used by field, method and class declarations).
2. "Main model": This is a "legacy" from the initial implementation. This model provides the OWL class`SoftwareArtifactFile`. It is unclear (as of 2021-05-06), why this has been kept its own ontology and was not integrated into the famix ontology. Only the `SourceFile`s are modeled in this ontology.
3. `DefinedTypeCache`: The ontology distinguished types which are defined in the analyzed project and "external" types. Additionally, each unique type is modeled by its own OWL individual in the ontology. Thus, a mapping between (fully qualified) type names and the associated OWL ontology is needed. This class fulfills these purposes. During the first transformation step (type resolution) all user defined types are registered in this cache. The corresponding individual is stored, too. During the second step, the cache is queried when the individual for a particular type is needed. If no individual is stored, the type is assumed to be an external one and a new individual is created.
4. `AnnotationAttributeCache`: The same applies to annotation attributes. This class is thus very similar to `DefinedTypeCache`. The only differencea are the type of cached objects and the names.

Additionally, the `FamixOntology` class has a "finalizing" method which combines the different ontologies. 

A further note on the caches: "Cache misses" are not expected to happen (this is checked via assertions). Thus, it should always be checked whether the cache contains the given type/attribute name before attempting to get the associated individual. 

# Design Decisions (Parsers)

The general process of each parser is supposed to be as follows:

1. Create a new `Project` object.
2. **Populate the `Project`**: Read each source file in the project. For each file:
  1. **Top-down visiting**: Visit all relevant elements (class/method/field/... declarations, annotations, modifiers, etc.). The visitor pattern is useful here. For instance, one visitor could be written for each file, which creates class, import, etc. declaration visitors and let them visit the corresponding element. The class visitor would use method, field, etc. visitors. The overall approach envisioned here (and used by the Java parser) is "kind-of" recursive. 
  2. **Bottom-up modeling**: Each visitor (starting at the lowest level) creates a corresponding object from the classes provided in `owlify-famix` (`Method`, `Field`, etc.). Callers collect the created objects from their "child" visitors and creates their corresponding object (which is passed to the caller).
  3. Eventually, a `SourceFile` object should be created for the visited files. Add this to the `Project`.
3. Create a new `FamixOntology`.
4. Call the "model" method of the `Project`, pass the `FamixOntology` as a parameter.
5. Call the `getFinalModel()` method of the `FamixOntology` to get the final OWL ontology (as a Jena API model). The method executes some "finalizing" actions on the `FamixOntology`. Therefore, it shoudl only be called **once** and when the modelling is **finished**.
6. Return the resulting ontology to the toolchain.

The combination of visitors and the getters of the "model classes" allows unit testing. For instance, when you have a visitor for methods, your test could execute it on a file and check whether the created `Method` objects match the expectations (is the name correct, are the parameters/modifiers/... valid, etc.). 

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