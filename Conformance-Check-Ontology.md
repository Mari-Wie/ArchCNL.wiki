ArchCNL produces an OWL ontology which unifies the code and architecture model. This ontology contains also information about architecture violations if any have been detected. This site provides an overview on the OWL classes and properties with which this information is modeled.

All of the following classes are located in the __OWL namespace__ `<http://arch-ont.org/ontologies/architectureconformance#>`. Example queries are provided in the `SPARQL-Queries` directory of this repository. The following figure shows the most important classes and properties:

![](https://raw.githubusercontent.com/Mari-Wie/ArchCNL/master/doc/images/violation-ontology.svg)

Each architecture rule is modeled by an individual of `ArchitectureRule`. The rule in CNL of a rule is linked via `hasRuleRepresentation`.

For each violation of a rule, an individual of `ArchitectureViolation` which `violates` the rule is created. A `Proof` individual `proofs` the violation and contains further information about the violation. 

Each architecture rule is viewed as a constraint. For each violation, some statements are valid in the code model. These are `AssertedStatement`s. Other statements are not satisfied by the code model, i.e. they could not be inferred by the reasoning engine. These are the `NotInferredStatement`s. A `Proof` `hasAssertedStatement`s and `hasNotInferredStatement`s. 