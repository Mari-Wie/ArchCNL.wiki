WORK IN PROGRESS

THIS SITE DOCUMENTS PARTS OF ARCHCNL WHICH *MAY* BE ADDED IN THE FUTURE

ArchCNL uses the [Maven failsafe plugin](http://maven.apache.org/surefire/maven-failsafe-plugin/) for integration testing. Integration tests must 

1. be written with Junit (4),
2. have a name ending with `*IT`
3. be located in the `src/integration-test/java` directory of the tested module.

The integration tests are executed when Maven's `verify` phase is executed (`mvn verify`). `mvn package` will not execute them. The integration tests require that a Stardog instance is running on the same host on port the default port (5820) with default credentials (username: ``; password: ``).

## Known Issues

Integration tests are not yet included in the CI pipeline. The reason is that the required Stardog instance requires a valid license. The solution of this issue was postponed.
