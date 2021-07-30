**Note** As of 2021-01-08, ArchCNL's grammar is defined by [this](https://github.com/Mari-Wie/ArchCNL/blob/master/org.architecture.cnl.parent/org.architecture.cnl/src/main/java/org/architecture/cnl/ArchCnl.xtext) Xtext file.

## Grammar in Backus-Naur Form (BNF)

### General rule structure
* `<Rule> = (<EveryRule> | <OnlyCanRule> | <ConditionalRule> | <NegationRule> | <FactStatement>) '.'`

### Types of rules
* `<EveryRule> ::= 'Every' <ConceptExpression> (<MustRule> | <CanOnlyRule> | <CardinalityRule> | <SubConceptRule>)`
    * `<MustRule> ::= 'must' <Object>`
    * `<CanOnlyRule> ::= 'can-only' <Object>`
    * `<CardinalityRule> ::= 'can' <Object>`
    * `<SubConceptRule> ::= 'must' 'be' <ConceptExpression>`
* `<OnlyCanRule> ::= 'Only' <ConceptExpression> 'can' <Object>`
* `<ConditionalRule> ::= 'If' <ConceptExpression> <ObjectRelation> <ConceptExpression> ',' 'then' 'it' 'must' <ObjectRelation> 'this' <ConceptExpression>`
* `<NegationRule> ::= ('Nothing' | 'No' <ConceptExpression>) 'can' <Object>`
* `<FactStatement> ::= 'Fact:' (<ConceptAssertion> | <RoleAssertion>)`

### Intermediate non-terminals
* `<ObjectConceptExpression> ::= (<Relation> [('at-most'|'at-least'|'exactly') <INT>] <ConceptExpression>) | (<DatatypeRelation> <DataStatement>)`
* `<ConceptExpression> ::= ['a'|'an'] <Concept> {<ThatExpression>}`
* `<Object> ::= <Anything> | (<ObjectConceptExpression> {('and' | 'or') <objectConceptExpression>})`
* `<Relation> ::= <ObjectRelation> | <DatatypeRelation>`
* `<DatatypeRelation> ::= <RELATION_NAME> 'equal-to'`
* `<ObjectRelation> ::=  <RELATION_NAME>`
* `<Anything> ::= <Relation> 'anything'`
* `<ThatExpression> ::= 'that' '(' <Statement> {'and' <Statement>} ')'`
* `<Statement> ::= <Relation> (<ConceptExpression> | <DataStatement> | <VariableStatement>)`
* `<VariableStatement> ::= <Concept> <Variable>`
* `<DataStatement> ::= <STRING> | <INT>`
* `<ConceptAssertion> ::= <NAME> 'is' ('a'|'an') <Concept>`
* `<RoleAssertion> ::= <ObjectPropertyAssertion> | <DatatypePropertyAssertion>`
* `<DatatypePropertyAssertion> ::= <NAME> <DatatypeRelation> (<STRING> | <INT>)`
* `<ObjectPropertyAssertion> ::= <NAME> <ObjectRelation> <NAME>`
* `<Concept> ::= <NAME>`
* `<Variable> ::= <VARIABLE_NAME>`

### Terminals
* `<RELATION_NAME> ::= '[a-z][a-zA-Z]+'` (i.e. it starts with a lowercase letter)
* `<NAME> ::= '[A-Z][a-zA-Z]+'` (i.e. it starts with an uppercase letter)
* `<VARIABLE_NAME> ::= '[A-Z]'`
* `<INT> ::= ['+'|'-'] '(0-9)+'`
* `<STRING> ::= '"[char]*"'` (`[char]` is the set of all ASCII characters)