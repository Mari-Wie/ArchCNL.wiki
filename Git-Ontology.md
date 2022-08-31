# Main Ontology

The final code model created by ArchCNL depends on which parsers are used. All parsers comply with the following common "super-ontology":

![](https://raw.githubusercontent.com/Mari-Wie/ArchCNL/master/doc/images/main-ontology.svg)

The properties and classes are defined in the OWL namespace `http://arch-ont.org/ontologies/main.owl#` (except built-in types such as string).

# Parsers

Apart from the object-oriented programming language parsers, there can be new parses implemented f.e. Git Parsing.

In the following, all properties and classes are defined in the OWL namespace `http://arch-ont.org/ontologies/git.owl#` and `http://arch-ont.org/ontologies/history.owl#`.

## Git
![image](https://user-images.githubusercontent.com/44804265/186596911-ca225cd5-ffee-4c5d-a48d-20dfa814d008.png)


## lastModified
Git Ontology was extended by a lastModifiedOn Property. This property was intended to relate it to the introducted rule validity. Concretely, the part of the code should only be checked/validated, if the rule validity fits into that date. The implementation/configuration of rules + mappings was not successful, but there are maybe other ways of doing it. The results were documented in the master thesis with the title: "Support of architecture evolution through architecture monitoring with
ArchCNL".

