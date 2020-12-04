## System Requirements

- at least JRE 1.8 must be installed
- a Stardog database instance must be available (see [here](https://github.com/Mari-Wie/ArchCNL/wiki/Installing-Stardog) for how to obtain one)

## Execute the ArchCNL JAR

1. Open a terminal and switch to the directory in which the ArchCNL JAR is stored. 
2. Type `java -jar <name-of-the-jar> <options> <project-path> <rules-file>` where
   - `<name-of-the-jar>` is the name of the ArchCNL JAR file,
   - `<project-path>` is the path to the project for which architecture conformance checking should be performed,
   - `<rules-file>` is the name of the AsciiDoc-file which contains the architecture rules and architecture-to-code mapping rules (see below), its path should be the concatenation of `<project-path>` and `<rules-file>`,
   - `<options>` are zero or more of the available arguments, see below.
3. ArchCNL stores any identified architecture violations in the Stardog database. For instance, Stardog Studio can be used to query them. Some example queries (written in SPARQL) are contained in the directory `SPARQL-Queries` of this repository.

## Available Command-Line Arguments

**Note:** An up-to-date list and explanation of arguments can be retrieved by executing the ArchCNL JAR file with the `-h` options.  
- `-c`, `--context=<context>`: Sets the OWL context which is used to store the code and architecture violation ontology. When this option is not set, it will be created from the database name.
- `-d`, `--database=<database>`: Name of the database in which the results will be stored. When no database with the given name exists on the database server, a new one will be created. The default value is `MWTest_<timestamp>` where `<timestamp>` is the timestamp of database creation.
- `-h`, `--help`: Displays a help message describing the arguments and exits. 
- `-s`, `--server=<server>`: Sets the address of the Stardog database server to which ArchCNL will connect. The default is `http://localhost:5820`.
- `-V`, `--version`: Displays the JAR file's version and exits. 

## Writing Architectural Rules

ArchCNL checks whether some project complies with specified architecture rules. It requires also architecture-to-code mapping rules. Rules of both types must (as of 2020-12-04) be specified in an asciidoc file (`*.adoc`). Architecture rules must be annotated with `[role="rule"]` and
mapping rules with `[role="mapping"]`. Architecture rules must be written in the CNL while mapping rules must be written as SWRL rules.

The BNF (Backus-Naur form) of the CNL is the following:

- `<rule> ::= <every-rule> | <only-can-rule> | <conditional-rule> | <negation-rule> | <facts>`
- `<every-rule> ::= 'Every' <concept-expression> (<must-rule> | <can-only-rule> | <cardinality-rule> | <subconcept-rule>)`
- `<negation-rule> ::= 'Nothing' 'can' <object> '.' | 'No' <concept-expression> 'can' <object>` '.'
- `<conditional-rule> ::= 'If' <concept-expression> <relation> <concept-expression> ',' 'then' 'it' 'must' <relation> 'this' <concept-expression> '.'`
- `<only-can-rule> ::= 'Only' <concept-expression> 'can' <object> '.'`
- `<subconcept-rule> ::= 'must' 'be' <concept-expression> '.'`
- `<must-rule> ::= 'must' <object> '.'`
- `<can-only-rule> ::= 'can-only' <object> '.'`
- `<cardinality-rule> ::= 'can' <object> '.'`
- `<object> ::= <anything> | (<object-concept-expression> (('and' | 'or') <object-concept-expression>)*)`
- `<anything> ::= <relation> 'anything'`
- `<object-concept-expression> ::= (<relation> ('at-most' | 'at-least' | 'exactly') <uint>)? <concept-expression> | (<datatype-relation> <datatype-statement>)`
- `<relation> ::= <object-relation> | <datatype-relation>`
- `<datatype-relation> ::= <relation-name> 'equal-to'`
- `<object-relation> ::= <relation-name>`
- `<concept-expression> ::= ('a' | 'an')? <concept> <that-expression>*`
- `<that-expression> ::= 'that' <statement-list>`
- `<statement-list> ::= 'and'? <relation> (<concept-expression> | <data-statement> | <variable-statement>)`
- `<variable-statement> ::= <concept> <variable>`
- `<data-statement> ::= <string> | <int>`
- `<fact> ::= (<concept-assertion> | <role-assertion>) '.'`
- `<concept-assertion> ::= <name> 'is' ('a' | 'an') <concept>` '.'`
- `<role-assertion> ::= (<object-property-assertion> | <datatype-property-assertion>) '.'`
- `<object-property-assertion> ::= <name> <relation> ('a'|'an') <concept>`
- `<datatype-property-assertion> ::= <name> <datatype-relation> (<string> | <int>)`
- `<concept> ::= <name>`
- `<variable> ::= <variable-name>`
- `<name> ::= [A-Z] [a-zA-Z]+` (i.e. it starts with an uppercase letter)
- `<variable-name> ::= [A-Z]`
- `<relation-name> ::= [a-z] [a-zA-Z]+` (i.e. it starts with a lowercase letter)
- `<uint> ::= [0-9]+`
- `<int> ::= (+|-)?[0-9]+`
- `<string> ::= "[char]*"` (`[char]` is the set of all ASCII characters)

### Example of an Architecture Rule

In natural language:

"Every aggregate must reside in a domain ring."

In the CNL (must be located in the asciidoc rule file):

`[role="rule"]`
`Every Aggregate must residein a DomainRing.`

### Example of a Mapping Rule

In natural language:

"Aggregates are classes with a name that ends in `Aggregate`."

In the SWRL (must be located in the asciidoc rule file):

`[role="mapping"]`
`isAggregate: (?class rdf:type famix:FamixClass) (?class famix:hasName ?name) regex(?name, '(\\w||\\W)*\\.(\\w||\\W)*Aggregate') -> (?class rdf:type architecture:Aggregate)`