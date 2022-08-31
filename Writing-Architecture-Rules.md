ArchCNL checks whether some project complies with specified architecture rules. These rules define valid relations between architectural entities and concepts. How these relations and entities/concepts can be mapped to the source code is defined by a separate set of rules, the architecture-to-code mapping. Both architecture and mapping rules must (as of 2020-12-04) be specified in an asciidoc file (`*.adoc`). Architecture rules must be annotated with `[role="rule"]` and
mapping rules with `[role="mapping"]`.

## Architecture Rules

Architecture rules must be written in ArchCNL's CNL (constrained natural language).
The syntax of the CNL is defined [here](https://github.com/Mari-Wie/ArchCNL/wiki/ArchCNL's-CNL).

### Examples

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

### Rule validity
The existing rule tag can be extended by a validity to store a validity of rules in the ontology as well.
Only valid rules would be considered for validation. This can support architecture evolution.
Following example can be used:
  ```Text
  [role="rule", validFrom="2022-08-17", validUntil="2022-09-08"]
  No LayerTwo can use LayerOne.
  ```

## Mapping Rules

The mapping rules are logical predicates. They state under which conditions some code artifact is one of your architectural concepts, and under which conditions some artifacts have some of your relations.
They must be written as SWRL rules.
When you have some concept or relation named `X` in your architecture rules, its name in the SWRL rule must be `architecture:X`. Note that relations must start with a lowercase letter, while concepts have to start with an uppercase letter. In general, the syntax is as follows

```Text
<rule-name>: <condition-1> <condition-2> <...> <condition-n> -> <conclusion>
```

where `condition`s are OWL-tuples or predicates and `<conclusion>` is an OWL tuple. In natural language, such a rule means that if all conditions are true, then the conclusion is also true. It is allowed to have multiple rules with the same `<rule-name>`. In this case, the "overall rule" is true, if any of the rules with its name evaluates to true.

A further extension is that variables can be used in the OWL-tuples. Variables start with a question mark `?<variable-name>`. The relations and OWL classes which can be used in the mapping rules depend on your installed plugins/parsers. For instance, when you have a parser that defines some OWL class `famix:FamixClass`, you can write a condition like `(?class rdf:type famix:Class)`. To get an overview about what OWL classes and relations are present in your database or to check your created mappings you can explore the Stardog database like it is explained [here](https://github.com/Mari-Wie/ArchCNL/wiki/Exploring-the-Ontology).

### Jena

Apache Jena is used to apply the rules. Therefore, it is useful to look at their formal specifications.

First off, the [informal description of the syntax](https://jena.apache.org/documentation/inference/#rules):

```text
Rule      :=   bare-rule .
          or   [ bare-rule ]
       or   [ ruleName : bare-rule ]

bare-rule :=   term, … term -> hterm, … hterm    // forward rule
or   bhterm <- term, … term    // backward rule

hterm     :=   term
or   [ bare-rule ]

term      :=   (node, node, node)           // triple pattern
or   (node, node, functor)        // extended triple pattern
or   builtin(node, … node)      // invoke procedural primitive

bhterm      :=   (node, node, node)           // triple pattern

functor   :=   functorName(node, … node)  // structured literal

node      :=   uri-ref                   // e.g. http://foo.com/eg
or   prefix:localname          // e.g. rdf:type
or   <uri-ref>          // e.g. <myscheme:myuri>
or   ?varname                    // variable
or   ‘a literal’                 // a plain string literal
or   ‘lex'^^typeURI              // a typed literal, xsd:* type names supported
or   number                      // e.g. 42 or 25.5
```

The "," seperators are optional.

There are also some [builtin primitives](https://jena.apache.org/documentation/inference/#RULEbuiltins).
The regexp primitive, `regex(?t, ?p)` is for example useful to separate Classes with specific endings in their names like "xyController".

### Examples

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

### Pitfalls

- Being too specific in mapping rules

  A mapping Rule, which declares relationships between two classes should not be too specific.

  For example, a "store" mapping is defined to check if an entity is only stored through repository classes.
  A simple mapping for that could be:

  ```Text
  [role="mapping"]
  storeMapping: (?class rdf:type architecture:Repository) (?class2 rdf:type architecture:StoredEntity) (?class famix:imports ?class2) -> (?class architecture:store ?class2)
  ```

  The problem here is the `class2` Variable. By only including the entities of the type StoredEntity, there can not be a violation, even if a non-entity is stored (e.g. imported in the repository here).

  The correct way would be

  ```Text
  [role="mapping"]
  storeMapping: (?class rdf:type architecture:Repository) (?class2 rdf:type famix:FamixClass) (?class famix:imports ?class2) -> (?class architecture:store ?class2)
  ```

  to check for all class entities.

- Checking outside the boundaries of the project code

  Only the source code inside the project is analyzed. This means, that one can not do any mappings through the usage of libraries.

  For example, all classes extending a base class "A" should have one `rdf:type`. But A is never extended directly, instead:

   ```Text
  A -|-> B -|-> C --> Y
          \
            --> X
  ```

  The code in the project consists of X and Y, A, B and C are library classes. The project boundaries are display as `|`.
  It could be checked, if Y extends C and if X extends B, but it is not possible to check if Y extends B (through C) or if X and Y both extend A.

- Choosing the wrong order of variables

  In the previous examples, all the triples either had the variable, that was written to as the first element, like this `(?class rdf:type famix:FamixClass)`, where `?class` contains a list of all `famix:FamixClass`, or as the last element, when access from another element was required, like this `(?class famix:hasName ?name)`, where `?class` was the list from above, and `?name`then contains a list of all the corresponding values of the property `hasName`.

  Unfortunately, there can be two directions of a relationship.

  ```Text
  [role="mapping"]
  (?annotationTypes rdf:type famix:AnnotationType) (?annotationTypeInstances famix:hasAnnotationType ?annotationTypes)
  ```

  In this example, `?annotationTypes` contains a list of `AnnotationType`, just like before. But to access the concrete instances and assign them to `?annotationTypeInstances`, the instances themselves hast to be asked if they have a relation to an annotation type, so to say.
  This is because an `AnnotationInstance` has a property of `hasAnnotationType`, but the `AnnotationType`does not have a property of `hasAnnotationInstances`.

  So if there is no result in a query, the solution could be to swap the order of variables.

- Not matching all contents with a regular expression

  The usage of the `regex(?t, ?p)` primitive is handy to match strings or to extract part of a string through groups with `regex(?t, ?p, ?m1, .. ?mn)`.
  But, always remember, that the primitive has to match the whole expression to succeed.

  Take the following string:
  `"this_should_not_be_matched.but_this_should"`.
  To only match `but_this_should` an attempt could be to use `regex('"this_should_not_be_matched.but_this_should"','(but_this_should)',?groupOne)`to get the matching string on variable `groupOne`.

  But this will not work, since not the entire string is matched.
  The more correct expression would be `regex('"this_should_not_be_matched.but_this_should"','.*(but_this_should)',?groupOne)`. With the `.*` the complete string before can be matched.

  And there would still be a problem, because this string, like all strings which are created through owlify-famix is "double-quoted". So to get the desired result, add a quote at the end. The starting quote will be matched by the `.*`: `regex('"this_should_not_be_matched.but_this_should"','.*(but_this_should)"',?groupOne)`

- Expecting literals to "just work"

  To filter for the value of a boolean, one can not just use "false" or "true".
  Consider the following example:

  `(?class famix:isExternal 'false'^^xsd:boolean)`

  `famix:isExternal` is a boolean, but accessing this boolean with the literal 'false' would not work. It is required by Jena, that the literal is typed. In this case, to the type boolean, like this: `'false'^^xsd:boolean`.
