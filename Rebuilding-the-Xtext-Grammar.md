**Disclaimer**: The following steps have been used to rebuild the grammar as of 2020-12-24. Future version might require a different procedure, so the `org.architecture.cnl.parent` must be backed up properly. 

**Warning**: Rebuilding the Xtext grammar should be only used as a last resort. However, it is necessary when grammar of ArchCNL is changed. 

1. Backup the `org.architecture.*` packages/directories.
1. Delete the `org.architecture.*` packages/directories.
2. Create a new Xtext project. Its name must be `org.architecture.cnl`. Its location must be the location of the "old" `org.architecture.cnl`. Enter `org.architecture.cnl.ArchCnl` in the field `Name` and `architecture` in the field `Extensions`. Select Java 11  (as of 2020-12-24) as the execution environment. Click `Next` and remove the check marks in the boxes `Eclipse Plugin` and `Generic IDE support`. Leave the check mark at `Testing` but change the Junit version to `4`. Select `Maven` as `Preferred build system` and `Gradle/Maven` as `Source Layout`. Finally, click the `Finish` button.
3. Replace the contents of the file `ArchCNL.xtext` with the contents of the same file from your backup. If you want to change the grammar, make your changes now. 
4. Right click on the file `ArchCNL.xtext` and select `Run As... -> Generate Xtext Artifacts` in the context menu.
5. Create the class `CNL2OWLGenerator` in the project `org.architecture.cnl` (its location should be `src/main/java/org.architecture.cnl/CNL2OWLGenerator.java`).
6. Replace the contents of the created class with the contents of your backup file.
7. Replace the contents of `org.architecture.cnl.generator.ArchcnlGenerator.xtend` with the contents of your backup file.
8. Open the `pom.xml` of the `org.architecture.cnl.parent` project. Add the `<parent>` section and all dependencies from your backup.
9. Open the `pom.xml` of the `org.architecture.cnl` project. Add all dependencies marked by the comments (`owl-wrapper`, `google inject` as of 2020-12-24) from your backup.
10. Create the new class `RuleTypeStorageSingleton` in the project `org.architecture.cnl` and add the contents from your backup.
10. Copy the unit tests from your backup back into the project `org.architecture.cnl`.
10. Right-click on the `org.architecture.cnl.parent` project and select `Maven -> Update Project` to fix the missing dependency errors.
11. Execute the tests of `org.architecture.cnl` and `conformancechecking-documentation` to verify that everything works as intended.