# ArchCNL

## Ontology-based Support for Architecture Evolution and Artifact Traceability

ArchCNL is a research prototype for the documentation and monitoring of software architectures which was created as part of a previous [project](https://www.inf.uni-hamburg.de/en/inst/ab/swk/research/current-research-projects/architecture-erosion.html). A formal description in terms of a Controlled Natural Language (CNL) is used. By transforming the CNL to an ontology and parsing other artifacts to an ontology, the methods of the Semantic Web can be used to monitor the software architecture.
The task is to stabilize and expand the prototype. The aim is to create a simple to use tool that enables architects to easily get started operating the tool. One focus is on documenting and supporting architecture evolution and planning over time. Furthermore, by connecting additional artifacts, the documentation should be extended to the entire software development process and thus the traceability of these artifacts among each other should be supported. 

## Installation

1. ArchCNL depends on the Xtext and Xtend Eclipse plugins. Thus, Eclipse should be used for development. If they are not already installed,
you have to install the latest 2.* version of both Xtext and Xtend via the Eclipse marketplace (`Help->Eclipse Marketplace...`, search for `Xtend` and/or `Xtext`). 

2. ArchCNL uses a Stardog database. The easiest way to deploy one is by using a Docker container. Thus, install Docker if you have not already installed it. Stardog requires a license. Students can acquire an academic license [at the Stardog website](https://www.stardog.com/academic-trial/). To do so, the university e-mail address (Xsurname@informatik... for UHH informatics students) must be used for registration. Follow the website's instructions for **Docker**, obtain a license, and install a Stardog instance. 

3. Clone this repository onto your disk. Import the project into Eclipse. Make sure that `org.architecture.cnl.parent`, `org.architecture.cnl`, and `org.architecture.cnl.ide` are imported as their own projects by Eclipse (they should be visible as separate projects in the `Package Explorer` view). If this is not the case, you have to import them manually one by one.

4. ArchCNL uses Maven for dependency management and build configuration. You can build ArchCNL by executing `mvn clean package` in a terminal from the project's root directoy (you must install Maven for this approach), or by right-clicking on the `archcnl` project in the Eclipse `Project Explorer`, then selecting `Run As...->Maven build...`, and finally typing `clean package` into the `Goals` field (does not require that Maven is installed locally, as recent Eclipse versions come with Maven out of the box). Make sure that you have an internet connection as Maven will download the dependencies automatically.

4. Before ArchCNL can be started, the Stardog instance must be started. To do so, start your Stardog Docker container.

5. The previous step builds ArchCNL into a fat JAR, which contains all necessary dependencies. It can be found in the directory `cnl-toolchain/target` (`cnl-toolchain-<Version>.jar`). To execute it, open a terminal and type `java -jar <path-to-jar> <path-to-demo-project> <name-of-rule-file>` where
    - `<path-to-jar>` is the path to the created JAR file.
    - `<path-to-demo-project>` is the path to the root directory of the project for which architecture conformance checking should be performed. An example project can be downloaded [here](https://github.com/Mari-Wie/OnionArchitectureDemo).
    - `<name-of-rule-file>` is the name of the file which contains the CNL architecture rules and the CNL architecture-to-code mapping. Its path must be the concatenation of `<path-to-demo-project>` and `<name-of-rule-file>`. Example: When the rule file is`./OnionArchitecture/Demo/architecture-documentation-onion.adoc, `<path-to-demo-project>` should be `./OnionArchitectureDemo/` and `<name-of-rule-file>` should be `architecture-documentation-onion.adoc`.

This will create two subdirectories in the directory from which the JAR is executed: `logs` and `temp`. `logs` contains the log file of the run. `temp` contains interim results and may be deleted after the end of execution.

Alternatively, ArchCNL can also be executed from  Eclipse by right-clicking on the file `CNLToolchain.jave` in the `cnl-toolchain` package and selecting `Run As... -> Java Application`. The path of the project to analyse, the name of the rules file, and the address of the database server can be configured via the `config.properties` file in `cnl-toolchain/src/main/resources`.

## Troubleshooting

- `UnboundClasspathContainer` is thrown: Change the JRE to Java SE 1.8 (as of 2020-11-30) in the Eclipse `Build path->Libraries` dialogue. 