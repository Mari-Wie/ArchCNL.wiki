Parsers for new artifacts and programming languages should comply to the following:

- Implement the `OwlifyComponent` interface found in the `owlify-main` package.
- Store any OWL-ontologies that are read by your parser (e.g. because they define some OWL classes or relations) in this directory: `<your-module>/src/main/resources/ontologies/`.
- Make sure that your parser complies with the [logging conventions](https://github.com/Mari-Wie/ArchCNL/wiki/Logging).
- Work in progress