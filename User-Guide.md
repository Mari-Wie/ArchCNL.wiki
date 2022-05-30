# Performing Architecture Conformance Checking with ArchCNL

ArchCNL's purpose is to check whether the source code of a project complies with some architecture rules. These rules must be stored in an asciidoc file (`*.adoc`) (as of 2020-12-04). Furthermore, ArchCNL requires rules that map architectural concepts to the code. These rules provide an so called _architecture-to-code mapping_. They must also be stored in the asciidoc file. How architecture and mapping rules can be written is explained [[below|User-Guide#writing-architectural-rules]].

Once these rules have been specified, ArchCNL can be used to validate them. It stores any identified violations in a data base. How to launch ArchCNL and retrieve the results is explained [[below|User-Guide#execute-the-archcnl-jar]].

## Contents of this Page

- [Overview](#overview)
- [System Requirements](#system-requirements)
- [Start the ArchCNL GUI](#start-the-archcnl-gui)
- [Use Rule Pre-Sets](#use-rule-presets)
- [Execute ArchCNL via command line](#execute-ArchCNL-via-command-line)
- [Command-Line Arguments](#Command-Line-Arguments)
- [Testing your Installation](#Testing-your-Installation)
- [Writing Architectural Rules in an adoc file](#Writing-Architectural-Rules-in-an-adoc-file)
- [Retrieving Results manually from the Stardog DB](#Retrieving-Results-manually-from-the-Stardog-DB)
- [Troubleshooting](#Troubleshooting)

## Overview

This figure is taken from [1].

![ArchCNL Overview](https://github.com/Mari-Wie/ArchCNL/blob/master/doc/images/archcnl-paper-figure1.png)

[1]: Sandra Schroeder and Matthias Riebisch. ”An Ontology-Based Approach for Documenting and Validating Architecture Rules“. In: _Proceedings of the 12th European Conference on Software Architecture: Companion Proceedings_. ECSA ’18. Madrid, Spain: Association for Computing Machinery, 2018.

## System Requirements

Make sure that your system satisfies the following requirements:

- at least JRE 1.8 must be installed
- a Stardog database instance must be available (see [here](https://github.com/Mari-Wie/ArchCNL/wiki/Installing-Stardog) for how to obtain one)
- ArchCNL must be present as a JAR file in folder `\toolchain\target` (follow [these](https://github.com/Mari-Wie/ArchCNL/wiki/Building-ArchCNL) instructions for building one from source)

## Start the ArchCNL GUI

1. Switch to folder `\web-ui`
2. Execute `mvn jetty:run -P develop` 
   => Use Git Bash, if Win Cmd does not end (dead loop). The warnings may create an overflow in the console.
3. Start a web browser and call localhost:8080 
4. Use the ArchCnl GUI

## Use Rule Presets

ArchCNL supports the architect by providing predefined rules for specific architecture patterns and styles.
Variables, e.g., naming conventions of the particular architecture, are gathered in the Web GUI.
To use presets follow [[these instructions|Using-Rule-Presets]] after [starting the ArchCNL GUI](#start-the-archcnl-gui).

## Execute ArchCNL via command line

1. Open a terminal and switch to the directory in which the ArchCNL JAR is stored.
2. Type `java --add-opens java.base/java.lang=ALL-UNNAMED -jar <name-of-the-jar> <options> <project-path> <rules-file>` where
   - `<name-of-the-jar>` is the name of the ArchCNL JAR file,
   - `<project-path>` is the path to the project's Java source code directory for which architecture conformance checking should be performed,
   - `<rules-file>` is the path to the AsciiDoc-file which contains the architecture rules and architecture-to-code mapping rules (see below),
   - `<options>` are zero or more of the available arguments, see below.
3. ArchCNL stores any identified architecture violations in the Stardog database. For instance, Stardog Studio can be used to query them. Some example queries (written in SPARQL) are contained in the directory `SPARQL-Queries` of this repository.

## Command-Line Arguments

**Note:** An up-to-date list and explanation of arguments can be retrieved by executing the ArchCNL JAR file with the `-h` options.

```bash
Usage: ArchCNL CLI [-hvV] [-c=<context>] [-d=<database>] [-p=<password>]
                   [-s=<server>] [-u=<username>] <rules file> <project path> 
      <rules file>          The path to the rules file (*.adoc)
      <project path>        The path to the project's Java source directory (usually some kind of "/src")
  -c, --context=<context>   Specifiy the OWL-context // default: "http://graphs.org/" + database + "/1.0"
  -d, --database=<database> Specifiy the database name // default: "ArchCNL_" + CNLToolchain.createTimeSuffix()
  -h, --help                Show this help message and exit.
  -p, --password=<password> Specifiy the password for the database server // default: "admin"
  -s, --server=<server>     Specifiy the server // default: "http://localhost:5820"
  -u, --username=<username> Specifiy the username for the database server // default: "admin"
  -v, --verbose             Set the log level to ALL and output all log messages
  -V, --version             Print version information and exit.
  -rm-db, --remove-database Remove previous databases before adding new ones
  --parsers                 Specify the enabled parsers (comma-separated list), e.g. java,kotlin
```

## Testing your Installation

An example project is provided [here](https://github.com/Mari-Wie/OnionArchitectureDemo). After cloning the project, execute ArchCNL:

```bash
java --add-opens java.base/java.lang=ALL-UNNAMED -jar <name-of-the-jar> <options> <path-to-the-example-project>/src <path-to-the-example-project>/architecture-documentation-onion.adoc
```

The rule file (`architecture-documentation-onion.adoc`) defines two architecture rules, both are violated by the implementation. ArchCNL should detect both violations. Use Stardog Studio to explore the resulting ontology in the database. Further information on these violations is found there.

## Writing Architectural Rules in an adoc file

How the architecture to check can be specified is explained [here](https://github.com/Mari-Wie/ArchCNL/wiki/Writing-Architecture-Rules).

## Retrieving Results manually from the Stardog DB

ArchCNL stores a unified code and architecture model as well as detected architecture violations in an OWL ontology. This ontology is uploaded to the Stardog database. These results can be queried and/or inspected using either Stardog Studio or other OWL reasoners. More information is provided on [this page](https://github.com/Mari-Wie/ArchCNL/wiki/Conformance-Check-Ontology).

## Troubleshooting

By default, the ArchCNL toolchain displays only limited information on the console. This reduces the "clutter" on the screen.

If you need more information on some errors you have encountered, more detailed information can be found in the log files. When you execute the JAR file from some directory, the log files will be placed in a subdirectory `logs` in the same location.

Alternatively, the verbose flag `-v` can be used to output all logging information to the console

