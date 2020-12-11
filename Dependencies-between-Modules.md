# Code Dependencies

See the following figure for the dependencies between modules in this project. The package `cnl-toolchain` controls the execution, thus it depends on most other packages. The package `owlify-main` offers common functionality as well as a common interface for the different `parser` modules, which convert input artifacts to OWL ontologies. `org.architecture.cnl` contains the CNL translator. This is why the module `conformancechecking-documentation` (responsible for parsing the CNL architecture rules) depends on it.

The common package contains some data types that are used by multiple other packages. 

![Dependencies between modules](https://raw.githubusercontent.com/Mari-Wie/ArchCNL/master/doc/images/archcnl-dependencies.svg)

# Ontology Dependencies

Note that there are also dependencies between the different ontologies. Some modules, for instance the input parser ones, define their own OWL classes and relations. Such OWL elements are usually used by their output ontology files. For instance, the `famix-parser` defines OWL classes which represent Java code artifacts and their relations (as of 2020-12-11). These elements are defined in OWL ontology files. The standard location of these files is `<module-directory>/src/main/resources/ontologies` (used by the application) and `<module-directory>/src/test/resources/ontologies` (used by the tests). The output ontology files of such modules often contain a reference to the module's ontology file, where the elements are defined. Such a reference is similar to an `import` or `include` statement known from programming languages.

To put it in a nutshell, the general principle is that when some module or plugin refers to its "own" ontology files in its output ontology, these files must be available to all modules or plugins which are executed later in the tool chain. As long as the following two conditions are satisfied, this is case:

1. All such ontology files are stored in the aforementioned standard location `<module-directory>/src/main/resources/ontologies`. This ensures that they are stored in the `ontologies` subdirectoy of the tool chain's uber-JAR. 
2. All OWL elements defined in such a ontology file belong to the OWL namespace `http://arch-ont.org/ontologies/<filename>`, where `<filename>` is the name of the ontology file (including the `.owl` extension).