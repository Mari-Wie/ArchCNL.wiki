# Overview 

![](https://raw.githubusercontent.com/Mari-Wie/ArchCNL/master/doc/images/archcnl-module-responsibilities-and-flow.svg)

# Further notes on `owlify` and `owlify-famix`

`owlify` defines an interface `OwlifyComponent`. All modules which convert some project or source code artifacts (e.g. source files, git histories, Maven pom files, etc.) must implement this interface. The `toolchain` accesses these modules only via the `OwlifyComponent` interface in a uniform way. 

The `owlify-famix` module contains a reusable code model and its transformation into an OWL ontology appropriate for object-oriented languages. 

# Further notes on `architecture-description-parser` 

Parses the asciidoc file containing the architecture rules and the architecture-to-code mapping. Asciidoc meta tags are used to indicate the rule type:

- `[role="rule"]` for architecture rules,
- `[role="mapping"]` for mapping rules .

The mapping rules are written to a separate file which contains them in SWRL format. Its filename can be queried via `AsciiDocArc42Parser::getMappingFilePath()` (`mapping.txt` as of 2020-11-09).

The parsing of the architecture rules is structured as follows: Each rule is extracted to its own (temporary) "tmp{id}.architecture" file which contains the rule in CNL. These files are subsequently converted to OWL files one by one and will be deleted afterwards. 
The module `org.architecture.cnl` is used for the translation from the CNL to OWL statements.
The paths of all created OWL files can be queried via `AsciiDocArc42Parser::getOntologyPaths()` (`architecture{id}.owl` as of 2020-11-09).  

# Further notes on `org.architecture-cnl(.parent)`

Defines the CNL's grammar and contains a translator, which translates the CNL to OWL. It uses Xtext which generate most of the files found in this module and its submodules automatically.

Xtext allows to define grammars of domain specific languages (DSLs). Furthermore, it can generate the necessary Java code for parsers, validators, etc. for such a DSL.

The grammar of the ArchCNL DSL/CNL is defined in the Xtext file `ArchCnl.xtext` (located in `ArchCNL/org.architecture.cnl.parent/org.architecture.cnl/src/main/java/org/architecture/cnl/`).

The translation process itself can be invoked via the class `CNL2OWLGenerator`.

[Process of rebuilding this module if necessary](https://github.com/Mari-Wie/ArchCNL/wiki/Rebuilding-the-Xtext-Grammar)