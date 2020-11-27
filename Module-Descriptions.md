## `cnl-toolchain`

Combines all other modules and contains the `main()` method. It comprises only a single class, `CNLToolchain`. See [Toolchain Data and Work Flows](https://github.com/Mari-Wie/ArchCNL/wiki/Toolchain-Data-and-Work-Flows) for a high level description of its behavior.

## `conformancechecking-documentation`

Parses the asciidoc file containing the architecture rules and the architecture-to-code mapping. Asciidoc meta tags are used to indicate the rule type:

- `[role="rule"]` for architecture rules,
- `[role="mapping"]` for mapping rules .

The mapping rules are written to a separate file which contains them in SWRL format. Its filename can be queried via `AsciiDocArc42Parser::getMappingFilePath()` (`mapping.txt` as of 2020-11-09).

The parsing of the architecture rules is structured as follows: Each rule is extracted to its own (temporary) "tmp{id}.architecture" file which contains the rule in CNL. These files are subsequently converted to OWL ontology files one by one and will be deleted afterwards. 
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

## `org.architecture-cnl-*`

Defines the CNL's grammar and contains a translator, which translates the CNL to OWL. It uses two Eclipse plugins, Xtend and Xtext which generate most of the files found in this module and its submodules automatically.

Xtend is a Java-like programming language which is compiled to Java code via a code generator. Xtext allows to define grammars of DSLs (domain specific languages). Furthermore, it can generate the necessary Xtend code (and thus Java code) for parsers, validators, etc. for such a DSL.

The grammar of the ArchCNL DSL/CNL is defined in the Xtext file `ArchCnl.xtext` (located in `ArchCNL/org.architecture.cnl.parent/org.architecture.cnl/src/main/java/org/architecture/cnl/`).

This module has several "submodules":

- **'org.architecture-cnl.parent'**: The parent module. It links its child modules together (only required for Xtend).
- **'org.architecture-cnl'**: Contains the Xtext grammar for ArchCNL's DSL and the class `CNL2OWLGenerator` which translates from the DSL to OWL. 
The remaining source files are auto-generated and are used by `CNL2OWLGenerator`.
- **'org.architecture-cnl.ide'**: Contains source code generated by Xtext and Xtend. It could be used to write code in the DSL in Eclipse with features as auto-completion etc., however, this is not used as of 2020-11-09.

## `conformance-checking`

Responsible for storing architecture violations in the final ontology.

## 'StardogConnector' 

Encapsulates the Stardog database. Access is provided via the interfaces `StardogDatabaseAPI` (general functionality), `StardogConnectionAPI` (setting up/tearing down a connection to the DB), and `StardogICVAPI` (functionality concerning integrity constraint). 

## `jena-api`

Provides and interface for ontology related operations and axioms. Used by the `org.architecture.cnl` package.