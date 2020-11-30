**Disclaimer**: This information is most likely partly outdated. Since the last time that this has been done, the different modules/packages have been moved to a single repository (thus there is no seperate `.git` directory for the packages) and the Maven build process has been altered (a fat JAR is build, as of 2020-11-30). However, the general procedure should still be similar.

**Warning**: This should be only used as a last resort. No guarantees are given that these steps work out correctly.

1. Backup the `org.architecture.*` packages/directories and their `.git` directory.
1. Delete the `org.architecture.*` packages/directories.
2. Create a new Xtext project. Its name must be `org.architecture.cnl`. Its location must be the location of the "old" `org.architecture.cnl`. Enter `org.architecture.cnl.ArchCnl` in the field `Name` and `architecture` in the field `Extensions`. Select Java SE 1.8 (as of 2020-11-30) as the execution environment. Click `Next` and remove the check marks in the boxes `Eclipse Plugin` and `Testing`. Select `Maven` as `Preferred build system` and `Gradle/Maven` as `Source Layout`. Finally, click the `Finish` button.
3. Replace the contents of the opened window with the contents of `Sicherung der ArchCNL-Grammatik_xtext.txt` (located in the `xtend-backups` directory of this repository).
4. Select `Run As... -> Generate Xtext Artifacts` in the context menu.
5. Create the class `CNL2OWLGenerator` in the project `org.architecture.cnl` (its location should be `src/org.architecture.cnl/CNL2OWLGenerator.java`).
6. Replace the contents of the created class with the contents of `Sicherung CNL2OWLGenerator.txt` (located in the `xtend-backups` directory of this repository).
7. Replace the contents of `org.architecture.cnl.generator.ArchcnlGenerator.xtend` with the contents of `Sicherung_ ArchcnlGenerator_xtend.txt` (located in the `xtend-backups` directory of this repository).
8. Add the projects `jena-api` and `common` to the class path.
9. Add the dependencies found in `Sicherung_architecture_cnl_pom.xml` (located in the `xtend-backups` directory of this repository) to the POM file of `org.architecture.cnl`.
10. Copy the `.git` directory back (your backup).
11. Pray.