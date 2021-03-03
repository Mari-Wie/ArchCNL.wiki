This site describes the data and work flow of the ArchCNL toolchain on a high level. The individual steps are triggered by `toolchain` module, while most steps themselves are implemented in the different other modules. The communication between these modules happens mostly via temporary files.

The behavior is summarised in the following figure: 

![data and work flow chart of the toolchain](https://raw.githubusercontent.com/Mari-Wie/ArchCNL/master/doc/images/archcnl-toolchain-flowchart.svg)

1. The toolchain calls the `AsciiDocArc24Parser` and passes the path of the asciidoc file to it which contains architecture rules and architecture-to-code mapping rules (both written in the CNL). The parser converts them to OWL ontologies and stores them in temporary files.
The identified architecture rules are returned as a list of `ArchitectureRule`s (a class from the `common` package).

2. The `FamixOntologyParser` from the `owlify-famix`module is used by the toolchain to convert the Java source code files of the analysed project to another OWL ontology, which is also written to a temporary file. In theory, other project-related artifacts such as the Maven `pom.xml`or the git history could be incorporated into this ontology. However, the current implementation does not these approaches. Nevertheless, the modules `owlify-maven` and `owlify-git` offer (untested, so probably not working out of the box) implementations of such parsers.

3. The toolchain uses the module `architecture-reasoning` to convert the temporary ontology files to a single ontology file (also in OWL format). This ontology combines the other ontologies and includes further information which can be inferred from the input ontologies.

4. The ontology created in the last step is stored in the data base. 

5. The architecture rules are added as integrity constraints to the database. The rules are passed as a list of `ArchitectureRule`s from the `common` module. Then, the database's integrity is checked. Each integrity violation corresponds to an architecture violation. The toolchain uses the `stardog-wrapper` module for this and the last step.

6. The module `conformance-checking` is used to add the results of this integrity check to the ontology. The checked rules and there violations (if present) are stored in a list of `CheckedRule`s while the code ontology is received via a temporary file.

7. The results are stored by the `stardog-wrapper` module in the database where they can be queried with other programmes.

Note that the use of the `ArchitectureRule` and `ConstraintViolationResultSet` classes for passing results between modules pose exceptions
to the general rule of using temporary files for passing results between modules. This harms the decoupling of modules and violates a "pure" plugin architecture. However, they are only data holders, and their data is unlikely to change. Thus, this violation is "accepted". Both classes (and their associated classes) are located in the `common` package.