The [Spotless](https://github.com/diffplug/spotless/tree/main/plugin-maven) Maven plugin is used to enforce Google's coding conventions for Java. The workflow is as follows:

1. Work in a feature branch.
2. Run `mvn spotless:apply` to format your code according to the convention.
3. Commit and push your changes.
4. Among other things, the CI pipeline executes the `verify` phase. During this phase, it is checked whether all changed files comply with the convention.
5. If any violations are found (none should be present when you executed step 2), view the pipeline's logs for more details on the cause.  

