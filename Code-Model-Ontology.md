# Notation

In the following figures, a directed edge `FamixClass -n-hasName-1-> string` means that there is an OWL property `hasName` where subjects belong to the OWL class `FamixClass`
and objects belong to the OWL class `string`. Each instance of `FamixClass` can appear up to one (1) time as the subject of this property, i.e. each individual has only one name. Each instance of `string` can appear an arbitrary number of times (n) as the object of this property, i.e. several classes can have the same name. 

# Main Ontology

The final code model created by ArchCNL depends on which parsers are used. All parsers comply with the following common "super-ontology":

![](https://raw.githubusercontent.com/Mari-Wie/ArchCNL/master/doc/images/main-ontology.svg)

The properties and classes are defined in the OWL namespace `http://arch-ont.org/ontologies/main.owl#` (except built-in types such as string).

# Famix Parsers

Parsers for object-oriented programming languages use the same ontology. These parsers are:

- the Java parser,
- the Kotlin parser,
- more will be added.


In the following, all properties and classes are defined in the OWL namespace `http://arch-ont.org/ontologies/famix.owl#` (except built-in types such as string).

## Types

![](https://raw.githubusercontent.com/Mari-Wie/ArchCNL/master/doc/images/famix-type-ontology.svg)

## Attributes/Fields

![](https://github.com/Mari-Wie/ArchCNL/blob/master/doc/images/famix-attribute-ontology.svg)

## Methods

![](https://github.com/Mari-Wie/ArchCNL/blob/master/doc/images/famix-method-ontology.svg)

## Parameters

![](https://github.com/Mari-Wie/ArchCNL/blob/master/doc/images/famix-parameter-ontology.svg)

## Local Variables

![](https://github.com/Mari-Wie/ArchCNL/blob/master/doc/images/famix-local-variable-ontology.svg)

## Namespaces

![](https://github.com/Mari-Wie/ArchCNL/blob/master/doc/images/famix-namespace-ontology.svg)

## Annotation Instances

![](https://github.com/Mari-Wie/ArchCNL/blob/master/doc/images/famix-annotation-individual-ontology.svg)