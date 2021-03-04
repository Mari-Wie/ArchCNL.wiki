Parsers for new artifacts and programming languages should comply to the following:

- Create a new maven submodule for your parser in the project.
- When your parser creates an OWL ontology for "Something", follow this naming convention:
    - directory: `owlify-something`
    - Maven groupId: `org.archcnl` (the same as the parent groupId),
    - Maven artifactId: `owlify-something`, 
    - root package (containing all your source files, subpackages, etc.): `org.archcnl.owlifysomething`
- Your parser class must implement the `OwlifyComponent` interface from the `owlify` package.
- Store any OWL-ontologies that are read by your parser (e.g. because they define some OWL classes or relations) in this directory: `<your-module>/src/main/resources/ontologies/`.
- Make sure that your parser complies with the [logging conventions](https://github.com/Mari-Wie/ArchCNL/wiki/Logging).
- Work in progress