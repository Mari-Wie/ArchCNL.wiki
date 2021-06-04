# Compatibility Constraints and Conventions for Parsers

Parsers for new artifacts and programming languages should comply to the following:

- Create a new maven submodule for your parser in the project.
- When your parser creates an OWL ontology for "<something>", follow this naming convention:
    - directory: `owlify-something`
    - Maven groupId: `org.archcnl` (the same as the parent groupId),
    - Maven artifactId: `owlify-<something>` (use `<something>-parser` instead for source parsers such as Java, Kotlin, ...), 
    - root package (containing all your source files, subpackages, etc.): `org.archcnl.owlify<something>`/`org.archcnl.<something>parser`
- Your parser class must implement the `OwlifyComponent` interface from the `owlify` package.
- (Only when this is not source parser) Store any OWL-ontologies that are read by your parser (e.g. because they define some OWL classes or relations) in this directory: `<your-module>/src/main/resources/ontologies/`. It should be named `<something>.owl`.
- Make sure that your parser complies with the [logging conventions](https://github.com/Mari-Wie/ArchCNL/wiki/Logging).
- Each file parsed by your parser must be represented by a `main:SoftwareAritfactFile` individual which `hasPath` the respective file path. All information extracted from a file should be linked in some way (i.e. using multiple "hops" via other properties is allowed). See [here](https://github.com/Mari-Wie/ArchCNL/wiki/Code-Model-Ontology#main-ontology) and the `owlify` module for further information. 

# Parsers for Object Oriented Programming Languages

The module `owlify-famix` is a reusable module which provides an (object oriented) code model and its transformation into an OWL ontology. For compatibility reasons, all source parsers (of object oriented languages) should use this module. `owlify-famix` provides some classes in its `codemodel` subpackage which should be populated by your parser. The created objects are aggregated hierarchically. In the end, you create a single `Project` object for the analyzed project (all of its parts written in the language parsed by your parser). Then, invoke the `modelIn(FamixOntology)` method on this
`Project` and call the `finalize()` method on the `FamixOntology` to transform the whole aggregate into OWL. The resulting Jena API model should be returned from the `OwlifyComponent.transform()` method. 

Further details on `owlify-famix` and its usage can be found on [this page](https://github.com/Mari-Wie/ArchCNL/wiki/Famix-Parser---Design) and in the javadoc comments in the code. The `java-parser` (as well as its unit tests) can also be used as an example and as further reference.

The creation of `codemodel` objects benefits from the visitor pattern and a "top-down visiting, bottom-up creation" process. This is (for instance) utilized in the `java-parser`.

# "Ontology Enumeration Pattern"

## Problem

The transformation into an OWL ontology requires that only the ontology classes and properties defined in the base ontology are used. Moreover, the names of created individuals should follow a consistent pattern. Properties are used across several ontology classes.

## Solution

Define an `Ontology` class. Create three nested enumerations. One for the defined ontology classes, one for the datatype properties, and one for the object properties. Add the "names" (URI without the namespace, e.g. `http://org.archcnl.something#MyClass` -> `MyClass`) as members to these enumerations. Define the namespace/prefix as a constant `NAMESPACE` in the `Ontology` class. Add `getUri()` methods to the enumerations:

```java
public class Ontology {
  private static final NAMESPACE = "http://org.archcnl.something#";

  public enum Classes {
    MyClass,
    MyOtherClass;

    public String getUri() {
      return NAMESPACE + name();
    }
  }

  public enum DatatypeProperties {
    Prop1,
    Prop2;

    public String getUri() {
      return NAMESPACE + name();
    }
  }

  public enum ObjectProperties {
    Prop3,
    Prop4;

    public String getUri() {
      return NAMESPACE + name();
    }
  }
}
``` 
Add further methods as needed (e.g. for creating individual names). 

## Advantages

- The ontology creation methods can now accept these enumerations as parameters. This limits them to valid values only. 
- The naming of the members ensures that the names of the ontology classes/properties can be easily changed. To do so, the name must be changed in the base ontology. Then, the corresponding enumeration member's name can be changed via automatic refactoring tools (e.g. Refactor->Rename in eclipse). The corresponding URI in the ontology can be retrieved via the `getURI()` method. 
- Further methods (if added) provide a single point for changes.