## `cnl-toolchain`

ArchCNL uses a "plugin" architecture. This module is the "main" module, which contains the `main()` method. The class `CNLToolchain` uses/calls all "plugin" modules and coordinates them in order to perform architecture conformance checking. See [Toolchain Data and Work Flows](https://github.com/Mari-Wie/ArchCNL/wiki/Toolchain-Data-and-Work-Flows) for a high level description of its behavior.

The class `CNLToolchainCLI` defines a command line interface (CLI) which is used by the JAR. It allows the user to specify the parameters, for instance the location of the project to analyse. When ArchCNL is started from Eclipse, these parameters must be defined in the resource file `(cnl-toolchain/src/main/resources/)config.properties`. The class `CNLToolchainProperties` is responisble for loading the parameters from this file. 

## `conformancechecking-documentation` 

Parses the asciidoc file containing the architecture rules and the architecture-to-code mapping. Asciidoc meta tags are used to indicate the rule type:

- `[role="rule"]` for architecture rules,
- `[role="mapping"]` for mapping rules .

The mapping rules are written to a separate file which contains them in SWRL format. Its filename can be queried via `AsciiDocArc42Parser::getMappingFilePath()` (`mapping.txt` as of 2020-11-09).

The parsing of the architecture rules is structured as follows: Each rule is extracted to its own (temporary) "tmp{id}.architecture" file which contains the rule in CNL. These files are subsequently converted to OWL files one by one and will be deleted afterwards. 
The module `org.architecture.cnl` is used for the translation from the CNL to OWL statements.
For each architecture rule, an `ArchitectureRule` object is created, which stores the path of the OWL file describing the rule. These objects
are passed to the `ArchitectureRules` singleton class. Additionally, the paths of all created OWL files can be queried via `AsciiDocArc42Parser::getOntologyPaths()` (`architecture{id}.owl` as of 2020-11-09).  

## `owlify-main`

Contains an interface (`OwlifyComponent`) which serves as an uniform interface to parsers which convert input artifacts other than the architecture/mapping rules to OWL ontology files, e.g. the `famix-parser` or `maven-parser`. The abstract class `AbstractOwlifyComponent` implements frequently used methods of this interface and can be used as a super class of new parsers.

## `famix-parser`

Responsible for parsing source code files and converting them to an OWL ontology. The parser is implemented in the class `FamixOntologyTransformer`(implements `owlifiy-main.core.OwlifyComponent`).

The path of the project to analyse is given to the parser, which will go through the files found there. Files that have a suffix corresponding to a supported programming language (e.g. `*.java`) are processed by a `{language}TypeVisitor`and `{language}ParserDelegator`. The parser uses these classes to convert the language-specific code to the language-independent Famix meta-model. As of 2020-11-09, only Java is supported. 

Finally, the results are stored in an OWL ontology file. Its name can be queried via 'FamixOntologyTransformer::getResultPath()' (`results.owl`as of 2020-11-09).

## history-parser

Converts a git history to an OWL ontology. The parser is implemented in the class `GitOntologyTransformer` (implements `owlifiy-main.core.OwlifyComponent`). The results is stored at the path returned by 'GitOntologyTransformer::getResultPath()' (`git_result.owl` as of 2020-11-09).

The parser takes the path to the project as input. When the project is a git repository, it extracts the information about commits, branches, and tags. They are transformed to the output OWL ontology. 

## maven-parser

Converts a Maven `pom.xml` to an OWL ontology. The parser is implemented in the class `MavenPOMFileParser` (implements `owlifiy-main.core.OwlifyComponent`). The results is stored at the path returned by 'MavenPOMFileParser::getResultPath()' (`maven_output.owl` as of 2020-11-09).

The parser takes the path to the project as input. If a Maven project file with the name `pom.xml` exists in the project directory, the file is parsed. The results are stored in the output ontology. Extracted information includes the project ID, the parent project (if it exists), dependencies, and Maven modules.

## `architecture-reasoning`

Combines different input ontology files (the ones containing the architecture-to-code mapping, the architecture rules, the code ontology, etc.) to a single ontology. Furthermore, reasoning is used to infer further facts (the implemented architecture). The results are stored in another OWL ontology file.
Its filename can be queried via `ExecuteMappingAPI::getReasoningResultPath()` (`mapped.owl` as of 2020-11-09).

Uses the Apache Jena library for reasoning and reading/writing OWL ontologies. Visit the [Apache Jena Documentation](https://jena.apache.org/documentation/) for an overview.

## `org.architecture-cnl(.parent)`

Defines the CNL's grammar and contains a translator, which translates the CNL to OWL. It uses Xtend and Xtext which generate most of the files found in this module and its submodules automatically.

Xtend is a Java-like programming language which is compiled to Java code via a code generator. Xtext allows to define grammars of domain specific languages (DSLs). Furthermore, it can generate the necessary Xtend code (and thus Java code) for parsers, validators, etc. for such a DSL.

The grammar of the ArchCNL DSL/CNL is defined in the Xtext file `ArchCnl.xtext` (located in `ArchCNL/org.architecture.cnl.parent/org.architecture.cnl/src/main/java/org/architecture/cnl/`).

The translation process itself can be invoked via the class `CNL2OWLGenerator`.

[Process of rebuilding this module if necessary](https://github.com/Mari-Wie/ArchCNL/wiki/Rebuilding-the-Xtext-Grammar)

## `conformance-checking`

Responsible for storing architecture violations in the final ontology. It takes descriptions of architecture violations and the (mapped) code model, and combines them to a new ontology. Invoke this module via the interface `IConformanceCheck`.

## 'StardogConnector' 

Encapsulates the Stardog database. Access is provided via the interfaces `StardogDatabaseAPI` (general functionality such as establishing a connection, reading and writing data, etc. ) and `StardogICVAPI` (functionality concerning integrity constraint). 

## `jena-api`

Provides an interface for creating OWL ontology. In essence, it is just a pretty "dumb" wrapper of the library `org.semanticweb.owl`. Used by the `org.architecture.cnl` package.