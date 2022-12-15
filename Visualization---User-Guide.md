# Visualization of rules and mappings
Architecture rules can be visualized as UML diagrams together with their architecture-to-code mappings. Additionally, mappings can also be visualized on their own. The visualization component called _Arch2UML_ is located in the [web-ui](https://github.com/Mari-Wie/ArchCNL/tree/master/web-ui) project and can be accessed from the input side of the web interface.

Arch2UML turns rules and mappings into class diagrams in the textual notation of [PlantUML](https://plantuml.com/en/). PlantUML is then used to render the diagram.

The visualization employs colors to signal the content of the visualized architecture rule. Orange-red is used to show violations of the underlying architecture rule while royal blue is used to signal conformance.

## Example

![Every Aggregate must resideIn a DomainRing](https://user-images.githubusercontent.com/49919484/207832152-afb3bc2e-6325-4d68-aad7-430001f5aaec.png)

The diagram above is the result of visualizing the following rule together with its mapping from the [onion architecture demo](https://github.com/Mari-Wie/OnionArchitectureDemo). The UML comment boxes are employed to point out elements that are considered architecture concepts according to their mappings (here _Aggregate_ and _DomainRing_). Architecture relations like _resideIn_ are highlighted by a bold arrow with a comment box next to it.

```
[role="rule"]
Every Aggregate must resideIn a DomainRing.

[role="mapping"]
isAggregate: (?class rdf:type famix:FamixClass) (?class famix:hasName ?name) regex(?name, '(\\w||\\W)*\\.(\\w||\\W)*Aggregate') -> (?class rdf:type architecture:Aggregate)

[role="mapping"]
isDomainRing: (?package rdf:type famix:Namespace) (?package famix:hasName ?name) regex(?name, 'domain') -> (?package rdf:type architecture:DomainRing)

[role="mapping"]
resideInMapping: (?class rdf:type famix:FamixClass) (?package rdf:type famix:Namespace) (?package famix:namespaceContains ?class) -> (?class architecture:resideIn ?package)
```

## Usage

## How to read the diagrams

## Limitations

![Rule - Abdeckung](https://user-images.githubusercontent.com/49919484/207842132-795ac948-728c-42a0-b0c7-33d122375457.png)
![Statement - Abdeckung](https://user-images.githubusercontent.com/49919484/207842170-512f8341-4bb1-4fc3-a893-2af3cb34d5d6.png)
