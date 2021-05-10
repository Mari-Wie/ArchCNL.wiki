# Setting up the Javaparser and Symbol Resolver

```java
// set this to the "root" of the Java source files and packages
// for instance, this would be something like "path/to/your/project/src/main/java/" for Maven projects
final String pathToSourceRoot = "...";
// this are the paths to files which will be parsed
List<String> filesToParse = "...";

// set up the type solvers:
CombinedTypeSolver combinedTypeSolver = new CombinedTypeSolver();
// this one is needed for some special cases as java.lang.Object
combinedTypeSolver.add(new ReflectionTypeSolver());
// this one will identify all types defined in the analyzed projected
combinedTypeSolver.add(new JavaParserTypeSolver(pathToSourceRoot));
// set the parser to use these solvers
StaticJavaParser.setConfiguration(new ParserConfiguration().setSymbolResolver(new JavaSymbolSolver(combinedTypeSolver)));

for (String pathToSomeJavaFile : filesToParse) {
  // parse the file, get the unit (CompilationUnitFactory is a helper provided by ArchCNL)
  CompilationUnit unit = CompilationUnitFactory.getFromPath(pathToSomeJavaFile");

  // do something with the unit, e.g. let it accept visitors

  // ...
}

```