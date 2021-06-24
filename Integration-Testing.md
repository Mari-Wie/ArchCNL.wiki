**DISCLAMER: This page describes a future version of ArchCNL. The content described here will be added by [#157](https://github.com/Mari-Wie/ArchCNL/pull/157).**

# General

ArchCNL uses the [Maven failsafe plugin](http://maven.apache.org/surefire/maven-failsafe-plugin/) for integration testing. 

# Executing the Integration Tests

Navigate with a terminal to the root directory of ArchCNL, then type the following to execute the integration tests:

```bash
mvn verify
```

Make sure that a Stardog instance is reachable with the default CLI arguments (port `5820` on `localhost` with the user `admin` and password `admin` as of 2021-06-18). 

# Writing new Integration Tests

Integration tests must be located in the `src/integration-test/java/` directory of the tested module (place integration tests for the entire application in the module `toolchain`). Test resources should be stored in the `src/integration-test/resources/` directory. Integration tests should be written with JUnit (4). The test class must end with `*IT* (e.g. `EverythingWorksIT`).

# Problems with CI

Integration testing is not yet supported by the CI pipeline. The reason is that the CI server would have to launch a Stardog instance (e.g. as a docker container) which would require a valid license. The decision how the CI server can obtain such a license without making it publicly accessible has been postponed. 

The following solutions have been proposed so far:

- attempting to use Github action secrets to store the license,
- using an own integration server hosted by the university of hamburg,
- refactoring the `stardog-wrapper` package, tool chain, and the integration test so that there are two phases which do not require a Stardog instance: 
    1. Execute the tool chain up to the point where the combined architecture and code model would be loaded to Stardog for ICV. Test whether the file to be uploaded is valid.
    2. Execute the tool chain from the point where Stardog would return the ICV results. Use results from a previous execution (e.g. stored in a file) and test whether the remaining steps of the tool chain work as intended. 

These proposals should be investigated further and a decision must be made.
