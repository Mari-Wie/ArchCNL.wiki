ArchCNL uses Log4j for logging purposes. The parent `pom.xml` file includes the dependency to this library, therefore it has not to be included in each module's `pom.xml`. The `cnl-toolchain` module configures the logging globally via the `log4j2.xml` file located in `cnl-toolchain/src/main/resources`. By default, the log is written both to stdout and to a file. The console displays only the log level `INFO` and above, while the log files contain the logs from `DEBUG` level an above. These default configurations can be changed via the `log4j2.xml` file.

When logging should be added to a new class `<your-class>`, the class must define a logger:
```
private static final Logger LOG = LogManager.getLogger(<your-class>.class);
```

Subsequently, `LOG` can be used for logging with the configuration provided by the aforementioned `log4j2.xml` file.

Log4j offers several log levels. ArchCNL uses the following convention for log levels:

| Log level | Usage                                                            |
| :-------- | :--------------------------------------------------------------- |
| `FATAL`   | Unrecoverable error which requires the programme's termination   |
| `ERROR`   | Possibly recoverable error, execution might be able to continue  |
| `WARN`    | Events (but not errors) which may lead to follow-up errors       |
| `INFO`    | Informational purposes, e.g. progress messages, violations, etc. |
| `DEBUG`   | General debugging information (e.g. I/O,  etc.)                  |
| `TRACE`   | Fine-grained debugging information about the progress            |

Examples:

```
LOG.fatal("Database unavailable");
LOG.error("Rule " + rule.toString() + " cannot be parsed, ignoring it...");
LOG.info("Rule " + rule.toString() + " is violated!");
LOG.info("Parsing rule file...");
LOG.debug("Reading rule file " + filepath);
LOG.trace("Creating empty ontology");
```