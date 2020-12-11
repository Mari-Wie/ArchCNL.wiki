Parsers for new artifacts and programming languages should comply to the following:

- Implement the `OwlifyComponent` interface found in the `owlify-main` package.
- Store any OWL-ontologies that are read by your parser (e.g. because they define some OWL classes or relations) in this directory: `<your-module>/src/main/resources/ontologies/`. Make sure that you satisfy the conditions listed [here](https://github.com/Mari-Wie/ArchCNL/wiki/Dependencies-between-Modules#ontology-dependencies).
- Work in progress