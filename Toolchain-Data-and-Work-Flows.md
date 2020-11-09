This site describes the data and work flow of the ArchCNL toolchain on a high level. The individual steps are triggered by `cnl-toolchain` module, while most steps themselves are implemented in the different other modules. The communication between these modules happens with temporary files - with a few exceptions which will most likely be changed in the near future (06/11/20) to comply with the general behavior.
One such exception is that the parsed architecture rules are also stored by the `ArchitectureRules` Singleton class. These rules are then read during the conformance checking step.

In general, the `StardogConnector` module is used by the `cnl-toolchain` module to store ontologies in the DB. A violation of this rule occurs in the "store results in stardog" step, where the `conformance-checking` module takes care of this.

The behavior is summarised in the following figure: 


![data and work flow chart of the toolchain](https://github.com/Mari-Wie/ArchCNL/blob/feature/documentation/doc/images/archcnl-toolchain-flowchart.svg)

Firstly, the toolchain calls the `AsciiDocArc24Parser` and passes the path of the asciidoc file to it which contains architecture rules and architecture-to-code mapping rules (both written in the CNL). The parser converts them to OWL ontologies and stores them in temporary files.
The architecture rules are also stored in the `ArchitectureRules` singleton class.

Secondly, a `FamixOntologyParser` from the `famix-parser`module used by the toolchain to convert the Java source code files of the analysed project to another OWL ontology, which is also written to a temporary file. In theory, other project-related artifacts such as the Maven `pom.xml`or the git history could be incorporated into this ontology. However, the current implementation does not these approaches. Nevertheless, the modules `maven-parser` and `history-parser` offer implementations of such parsers.

Thirdly, the toolchain uses the module `architecture-mappings` to convert the temporary ontology files to a single ontology file (also in OWL format). This ontology combines the other ontologies and further information which can be inferred from the input ontologies.

Fourthly, the temporary file written in the last step is stored in the data base. The toolchain uses the `StardogConnector` module for this.

Finally, the module `conformance-checking` is used to perform the actual architecture conformance checking. It accesses the data base and the architecture rules stored in the `ArchitectureRules` singleton to identify architecture violations. The results are stored by the module itself in the database using the `StardogConnector` module. Note that this last step causes an unwanted dependency between the two modules, which harms the desired decoupling of modules.