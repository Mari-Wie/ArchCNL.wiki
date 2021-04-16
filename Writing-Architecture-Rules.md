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