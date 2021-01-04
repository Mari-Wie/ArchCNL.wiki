# Code Dependencies

See the following figure for the dependencies between modules in this project. The package `cnl-toolchain` controls the execution, thus it depends on most other packages. The package `owlify-main` offers common functionality as well as a common interface for the different `parser` and `owlifiy` modules, which convert input artifacts to OWL ontologies. `org.architecture.cnl` contains the CNL translator. This is why the module `conformancechecking-documentation` (responsible for parsing the CNL architecture rules) depends on it.

The common package contains some data types that are used by multiple other packages. 

![Dependencies between modules](https://raw.githubusercontent.com/Mari-Wie/ArchCNL/master/doc/images/archcnl-dependencies.svg)