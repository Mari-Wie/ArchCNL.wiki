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

![](https://user-images.githubusercontent.com/59056268/160842065-ba3e5c6e-ac59-4144-b58b-26830e4429fe.svg)

## Attributes/Fields

![](https://user-images.githubusercontent.com/59056268/160838056-a48cc016-dab5-4083-9d20-fff2459a305f.svg)

## Methods

![](https://user-images.githubusercontent.com/59056268/160842962-95e69ae5-f041-4605-87a4-900261a0ee8d.svg)

## Parameters

![](https://user-images.githubusercontent.com/59056268/160843829-e2060faa-66cd-4d74-9339-5c872aa09bd6.svg)

## Local Variables

![](https://user-images.githubusercontent.com/59056268/160844610-8be9942c-2e4f-46df-af86-103391dc2951.svg)

## Namespaces

![](https://github.com/Mari-Wie/ArchCNL/blob/master/doc/images/famix-namespace-ontology.svg)

## Annotation Instances

![](https://github.com/Mari-Wie/ArchCNL/blob/master/doc/images/famix-annotation-individual-ontology.svg)