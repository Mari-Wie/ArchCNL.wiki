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



## `famix-parser`

Responsible for parsing source code files and converting them to an OWL ontology. The parser ('FamixOntologyTransformer') implements `OwlifyComponent`.

The path of the project to analyse is given to the parser, which will go through the files found there. Files that have a suffix corresponding to a supported programming language (e.g. `*.java`) are processed by a `{language}TypeVisitor`and `{language}ParserDelegator`. The parser uses these classes to convert the language-specific code to the language-independent Famix meta-model. As of 2020-11-09, only Java is supported. 

Finally, the results are stored in an OWL ontology file. Its name can be queried via 'FamixOntologyTransformer::getResultPath()' (`results.owl`as of 2020-11-09).

## `architecture-reasoning`

Combines different input ontology files (the ones containing the architecture-to-code mapping, the architecture rules, the code ontology, etc.) to a single ontology. Furthermore, reasoning is used to infer further facts (the implemented architecture). The results are stored in another OWL ontology file.
Its filename can be queried via `ExecuteMappingAPI::getReasoningResultPath()` (`mapped.owl` as of 2020-11-09).

Uses the Apache Jena library for reasoning and reading/writing OWL ontologies. Visit the [Apache Jena Documentation](https://jena.apache.org/documentation/) for an overview.

## `conformance-checking`

Accesses the database and the `ArchitectureRule`s stored in the `ArchitectureRules` singleton class to perform conformance checking. The results are stored in the database by the module itself.