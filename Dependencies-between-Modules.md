# Code Dependencies

See the following figure for the dependencies between modules in this project. Most modules are used as plugins. Exceptions are:

- `toolchain` controls the execution, and uses the plugin modules
- `owlify-main` is the "foundation" for all parser modules (which convert input artifacts to OWL ontologies)
- `org.architecture.cnl` contains the CNL translator, it is used by`architecture-description-parser`
- `owlify-famix` is the foundation for all object-oriented parsers and contains reusable components
- `common` contains some data types used by several other modules

![Dependencies between modules](https://raw.githubusercontent.com/Mari-Wie/ArchCNL/master/doc/images/archcnl-dependencies.svg)