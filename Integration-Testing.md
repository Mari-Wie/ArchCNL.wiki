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
