# Main Ontology

The final code model created by ArchCNL depends on which parsers are used. All parsers comply with the following common "super-ontology":

![](https://raw.githubusercontent.com/Mari-Wie/ArchCNL/master/doc/images/main-ontology.svg)

The properties and classes are defined in the OWL namespace `http://arch-ont.org/ontologies/main.owl#` (except built-in types such as string).

# Parsers

Apart from the object-oriented programming language parsers, there can be new parses implemented f.e. Git Parsing.
For Parsing an Git-Ontology, Eclipse jgit is used (https://www.eclipse.org/jgit/). In this extraction, the transformer will create an ontology for: Repository, Branches, Tags, Commits. The search for a git file will be based on the source path, that will be given in the start of the validation. 
It will search for a ".git" file recursivley. If no file will be found, no git ontology can be used.

In the following, all properties and classes are defined in the OWL namespace `http://arch-ont.org/ontologies/git.owl#` and `http://arch-ont.org/ontologies/history.owl#`.

## Git
![image](https://user-images.githubusercontent.com/44804265/186596911-ca225cd5-ffee-4c5d-a48d-20dfa814d008.png)


## lastModified
Git Ontology was extended by a lastModifiedOn Property. This property was intended to relate it to the introducted rule validity. Concretely, the part of the code should only be checked/validated, if the rule validity fits into that date. The implementation/configuration of rules + mappings was not successful, but there are maybe other ways of doing it. The results were documented in the master thesis with the title: "Support of architecture evolution through architecture monitoring with
ArchCNL".
Sample owl code:
```
<j.2:SoftwareArtifactFile rdf:about="http://arch-ont.org/ontologies/main.owl#SoftwareArtifactFile/C:\Users\Felix\cnlTest\cnlTest\src\cnlTest\Test2Repository.java">
    <j.2:hasPath>C:\Users\Felix\cnlTest\cnlTest\src\cnlTest\Test2Repository.java</j.2:hasPath>
    <j.2:containsArtifact rdf:resource="http://arch-ont.org/ontologies/famix.owl#FamixClass/cnlTest.Test2Repository"/>
    <j.1:lastModifiedOn>Fri Jun 24 15:54:59 CEST 2022</j.1:lastModifiedOn>
    <j.1:hasVersion>
      <j.1:Version rdf:about="http://arch-ont.org/ontologies/git.owl#version_1">
        <j.1:hasVersionNumber rdf:datatype="http://www.w3.org/2001/XMLSchema#long"
        >1</j.1:hasVersionNumber>
      </j.1:Version>
    </j.1:hasVersion>
  </j.2:SoftwareArtifactFile>

