# Performing Architecture Conformance Checking with ArchCNL

ArchCNL's purpose is to check whether the source code of a project complies with some architecture rules. These rules must be stored in an asciidoc file (`*.adoc`) (as of 2020-12-04). Furthermore, ArchCNL requires rules that map architectural concepts to the code. These rules provide an so called _architecture-to-code mapping_. They must also be stored in the asciidoc file. How architecture and mapping rules can be written is explained [[below|User-Guide#writing-architectural-rules]].

Once these rules have been specified, ArchCNL can be used to validate them. It stores any identified violations in a data base. How to launch ArchCNL and retrieve the results is explained [[below|User-Guide#execute-the-archcnl-jar]].

## Contents of this Page

- [Overview](#overview)
- [Execute the ArchCNL JAR](#execute-the-archcnl-jar)
- [Testing your Installation](#Testing-your-Installation)
- [Command-Line Arguments](#Command-Line-Arguments)
- [Writing Architectural Rules](#Writing-Architectural-Rules)
- [Troubleshooting](#Troubleshooting)

## Overview

This figure is taken from [1].

![ArchCNL Overview](https://github.com/Mari-Wie/ArchCNL/blob/master/doc/images/archcnl-paper-figure1.png)

[1]: Sandra Schroeder and Matthias Riebisch. ”An Ontology-Based Approach for Documenting and Validating Architecture Rules“. In: _Proceedings of the 12th European Conference on Software Architecture: Companion Proceedings_. ECSA ’18. Madrid, Spain: Association for Computing Machinery, 2018.

## System Requirements

Make sure that your system satisfies the following requirements:

- at least JRE 1.8 must be installed
- a Stardog database instance must be available (see [here](https://github.com/Mari-Wie/ArchCNL/wiki/Installing-Stardog) for how to obtain one)
- ArchCNL must be present as a JAR file (follow [these](https://github.com/Mari-Wie/ArchCNL/wiki/Building-ArchCNL) instructions for building one from source)

## Execute the ArchCNL JAR

1. Open a terminal and switch to the directory in which the ArchCNL JAR is stored.
2. Type `java -jar <name-of-the-jar> <options> <project-path> <rules-file>` where
   - `<name-of-the-jar>` is the name of the ArchCNL JAR file,
   - `<project-path>` is the path to the project for which architecture conformance checking should be performed,
   - `<rules-file>` is the name of the AsciiDoc-file which contains the architecture rules and architecture-to-code mapping rules (see below), its path should be the concatenation of `<project-path>` and `<rules-file>`,
   - `<options>` are zero or more of the available arguments, see below.
3. ArchCNL stores any identified architecture violations in the Stardog database. For instance, Stardog Studio can be used to query them. Some example queries (written in SPARQL) are contained in the directory `SPARQL-Queries` of this repository.

## Testing your Installation

An example project is provided [here](https://github.com/Mari-Wie/OnionArchitectureDemo). After cloning the project, execute ArchCNL:

```bash
java -jar <name-of-the-jar> <options> <path-to-the-example-project> architecture-documentation-onion.adoc
```

The rule file (`architecture-documentation-onion.adoc`) defines two architecture rules, both are violated by the implementation. ArchCNL should detect both violations. Use Stardog Studio to explore the resulting ontology in the database. Further information on these violations is found there.

## Command-Line Arguments

**Note:** An up-to-date list and explanation of arguments can be retrieved by executing the ArchCNL JAR file with the `-h` options.

```bash
Usage: ArchCNL CLI [-hvV] [-c=<context>] [-d=<database>] [-p=<password>]
                   [-s=<server>] [-u=<username>] <project path> <rules file>
      <project path>        The path to the project
      <rules file>          The path to the rules, relative to the project path
  -c, --context=<context>   Specifiy the context
  -d, --database=<database> Specifiy the database name
  -h, --help                Show this help message and exit.
  -p, --password=<password> Specifiy the password for the database server
  -s, --server=<server>     Specifiy the server
  -u, --username=<username> Specifiy the username for the database server
  -v, --verbose             Set the log level to ALL and output all log messages
  -V, --version             Print version information and exit.
```

## Writing Architectural Rules

ArchCNL checks whether some project complies with specified architecture rules. These rules define valid relations between architectural entities and concepts. How these relations and entities/concepts can be mapped to the source code is defined by a separate set of rules, the architecture-to-code mapping. Both architecture and mapping rules must (as of 2020-12-04) be specified in an asciidoc file (`*.adoc`). Architecture rules must be annotated with `[role="rule"]` and
mapping rules with `[role="mapping"]`.

Architecture rules must be written in ArchCNL's CNL (constrained natural language).
The syntax of the CNL is defined [here](https://github.com/Mari-Wie/ArchCNL/wiki/ArchCNL's-CNL).

The mapping rules are logical predicates. They state under which conditions some code artifact is one of your architectural concepts, and under which conditions some artifacts have some of your relations.
They must be written as SWRL rules.
When you have some concept or relation named `X` in your architecture rules, its name in the SWRL rule must be `architecture:X`. Note that relations must start with a lowercase letter, while concepts have to start with an uppercase letter. In general, the syntax is as follows

```Text
<rule-name>: <condition-1> <condition-2> <...> <condition-n> -> <conclusion>
```

where `condition`s are OWL-tuples or predicates and `<conclusion>` is an OWL tuple. In natural language, such a rule means that if all conditions are true, then the conclusion is also true. It is allowed to have multiple rules with the same `<rule-name>`. In this case, the "overall rule" is true, if any of the rules with its name evaluates to true.

A further extension is that variables can be used in the OWL-tuples. Variables start with a question mark `?<variable-name>`. The relations and OWL classes which can be used in the mapping rules depend on your installed plugins/parsers. For instance, when you have a parser that defines some OWL class `famix:FamixClass`, you can write a condition like `(?class rdf:type famix:Class)`.

### Example of Architecture Rules

- In natural language:

  "Every aggregate must reside in a domain ring."

  In the CNL (must be located in the asciidoc rule file):

  ```Text
  [role="rule"]
  Every Aggregate must residein a DomainRing.
  ```

- In natural language:

  "The second layer cannot use the first layer."

  In the CNL:

  ```Text
  [role="rule"]
  No LayerTwo can use LayerOne.
  ```

### Example of Mapping Rules

- In natural language:

  "Aggregates are classes with a name that ends in `Aggregate`."

  In SWRL (must be located in the asciidoc rule file):

  ```Text
  [role="mapping"]
  isAggregate: (?class rdf:type famix:FamixClass) (?class famix:hasName ?name) regex(?name, '(\\w||\\W)*\\.(\\w||\\W)*Aggregate') -> (?class rdf:type architecture:Aggregate)
  ```

- In natural language:

  "A class uses another class when it has an attribute with the second class as its type or when it imports the other class."

  In SWRL:

  ```Text
  [role="mapping"]
  useMapping: (?class rdf:type famix:FamixClass) (?class2 rdf:type famix:FamixClass) (?f rdf:type famix:Attribute) (?class famix:definesAttribute ?f) (?f famix:hasDeclaredType ?class2) -> (?class architecture:use ?class2)

  [role="mapping"]
  useMapping: (?class rdf:type famix:FamixClass) (?class2 rdf:type famix:FamixClass) (?class famix:imports ?class2) -> (?class architecture:use ?class2)
  ```

## Troubleshooting

By default, the ArchCNL toolchain displays only limited information on the console. This reduces the "clutter" on the screen.

If you need more information on some error you have encountered, more detailed information can be found in the log files. When you execute the JAR file from some directory, the log files will be placed in a subdirectory `logs` in the same location.

Alternatively, the verbose flag `-v` can be used to output all logging information to the console
