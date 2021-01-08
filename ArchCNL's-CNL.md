**Note** As of 2021-01-08, ArchCNL's grammar is defined by [this](https://github.com/Mari-Wie/ArchCNL/blob/master/org.architecture.cnl.parent/org.architecture.cnl/src/main/java/org/architecture/cnl/ArchCnl.xtext) Xtext file.

## Grammar in Backus-Naur Form (BNF)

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