Follow these steps to build the ArchCNL JAR file:

1. ArchCNL requires Java 11. If you have not already installed JDK 11 (or higher), do so before you continue.
2. ArchCNL depends on the Xtext and Xtend Eclipse plugins. Thus, Eclipse should be used for development. Xtext and Xtend are already installed when you use Eclipse DSL. If you use another Eclipse version,
you have to install the latest 2.* version of both Xtext and Xtend via the Eclipse marketplace (`Help->Eclipse Marketplace...`, search for `Xtend` and/or `Xtext`). 

3. Follow the instructions [here](https://github.com/Mari-Wie/ArchCNL/wiki/Installing-Stardog) to install a Stardog database server.

4. Clone this repository onto your disk. 

   ```bash
   git clone https://github.com/Mari-Wie/ArchCNL.git
   ```
5. Import the project into Eclipse as a Maven project. 
   Make sure that all modules, `org.architecture.cnl.parent`, and `org.architecture.cnl` are imported as their own projects by Eclipse.
They should be visible as separate projects in the `Package Explorer` view. If this is not the case, you have to import them manually one by one. (Really? Isn't that just a view option - hierarchical vs flat?)

6. ArchCNL uses Maven for dependency management and build configuration. 
Make sure to have an active internet connection as Maven will download the dependencies automatically.
* You can build ArchCNL by executing `mvn clean install` in a terminal from the project's root directory (you must install Maven for this approach) (see Troubleshooting!)
* Or you can build ArchCNL by right-clicking on the `archcnl` project in the Eclipse `Project Explorer`, then selecting `Run As...->Maven build...`, and typing `clean package` into the `Goals` field. This does not require that Maven is installed locally as recent Eclipse versions come with Maven out of the box. 


7. Before ArchCNL can be started, the Stardog instance must be started. To do so, start your Stardog Docker container.

8. Run ArchCNL:
* The previous step builds ArchCNL into a fat JAR, which contains all necessary dependencies. It can be found in the directory `toolchain/target` (`toolchain-<Version>.jar`). To execute it, follow the instructions [here](https://github.com/Mari-Wie/ArchCNL/wiki/User-Guide#execute-the-archcnl-jar). 
This will create two subdirectories in the directory from which the JAR is executed: `logs` and `temp`. `logs` contain the log file of the run. `temp` contains interim results and may be deleted after the end of execution.
* Alternatively, ArchCNL can also be executed from  Eclipse. Right-click on the file `CNLToolchainCLI.java` in the `toolchain` package and select `Run As... -> Run Configuration ...`. Select `Java Application`, click the "New configuration' - Button, and switch to the `Arguments` tab. Enter the command line arguments (e.g. the database server to use, the path to the project, ...) there. After closing the dialog, you can start the program with your arguments by right-clicking on `CNLToolchainCLI.java` and selecting `Run As -> Java Application`.  

## Testing your Application

You can test your application following the steps provided [here](https://github.com/Mari-Wie/ArchCNL/wiki/User-Guide#testing-your-installation).

Another way is to execute the [integration tests](https://github.com/Mari-Wie/ArchCNL/wiki/Integration-Testing).

## Troubleshooting

- `UnboundClasspathContainer` is thrown: Change the JRE to Java SE 1.8 (as of 2020-11-30) in the Eclipse `Build path->Libraries` dialogue. 
- If you get the following error when running `mvn clean install`:  

`[ERROR] Failed to execute goal com.diffplug.spotless:spotless-maven-plugin:2.9.0:check (default) on project archcnl: The following files had format violations:
[ERROR]     CONTRIBUTING.md
...
...
` 

Then run `mvn spotless:apply` before running `mvn clean install`.

