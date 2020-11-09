See the following figure for the dependencies between modules in this project. Note that the dependency between `conformance-checking` and `StardogConnector` violates the planned architecture and will thus be removed in the near future (as of 06/11/20). The package `owlify-main` offers common functionality for the different `parser` modules, which convert input artifacts to OWL ontologies. `org.architecture.cnl` contains the CNL translator. This is why the module `conformancechecking-documentation` (responsible for parsing the CNL architecture rules) depends on it.

In addition to the dependencies shown in the figure, the package `cnl-toolchain` uses each module and executes them in order.

![Dependencies between modules](https://github.com/Mari-Wie/ArchCNL/blob/feature/documentation/doc/images/archcnl-dependencies.svg)
