This site describes the data and work flow of the ArchCNL toolchain on a high level. The individual steps are triggered by `cnl-toolchain` module, while most steps themselves are implemented in the different other modules. The communication between these modules happens with temporary files - with a few exceptions which will most likely be changed in the near future (06/11/20) to comply with the general behavior.
One such exception is that the parsed architecture rules are also stored by the `ArchitectureRules` Singleton class. These rules are then read during the conformance checking step.

In general, the `StardogConnector` module is used by the `cnl-toolchain` module to store ontologies in the DB. A violation of this rule occurs in the "store results in stardog" step, where the `conformance-checking` module takes care of this.

The behavior is summarised in the following figure: 


![data and work flow chart of the toolchain](https://github.com/Mari-Wie/ArchCNL/blob/feature/documentation/doc/images/archcnl-toolchain-flowchart.svg)