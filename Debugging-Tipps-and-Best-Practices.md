# OWL Ontologies

## Testing Small Ontologies

When the ontology to test contains only a few statements, it is feasible to check manually whether they are present. This should be the desired option for unit tests (if it is not feasible, your test does most likely to much). Example:

```java

@Test
void testSomeStatementIsCreated() {
    // Verify that the classes SomeClass and SomeOtherClass have the relation hasobjectproperty.
    // Adapt the code as needed to test datatype properties, individuals, etc.
    OntModel model = ...; // the ontology to test, as Apache Jena OntModel
    
    OntClass subject = model.getOntClass("http://example.org#SomeClass");
    OntClass object = model.getOntClass("http://example.org#SomeOtherClass");
    ObjectProperty predicate = model.getObjectProperty("http://example.org#hasobjectproperty");

    // verify that these things exist in the ontology
    assertNotNull(subject);
    assertNotNull(object); 
    assertNotNull(predicate);

    // verify that the statement exists
    assertTrue(model.contains(subject, predicate, object);
}

```

## Simple Approach for Testing Large Ontologies

Manually asserting that all statements are present will work for unit tests. However, this is in general not desirable for integration tests. 
When the naming of individuals in an ontology is deterministic, you can instead test whether two ontologies contain the same information with the following code:

```java

@Test
void testAreOntologiesEqual() {
    OntModel actual = ...; // the ontology to test, as Apache Jena OntModel
    OntModel expected = ...; // the expected ontology, as Apache Jena OntModel

    assertTrue(expected.isIsomorphicWith(actual));
}
```

Sometimes, ontologies contain location- or time-dependent data, e.g. file paths or dates. The corresponding statements must be removed before the test. E.g.

```java
// remove all statements where "http://example.org#absolutePath" is the predicate/relation
expected.removeAll(null, expected.getProperty("http://example.org#absolutePath"), null);
```

## Advanced Approach for Testing Large Ontologies

In some cases the naming of individuals is nondeterministic. For example, this is the case for `SoftwareArtifactFile`s in the famix parser. The above, simple approach will not work (on all machines) in this case. 

No solution for this problem has been identifed so far. Possible workarounds are to remove the nondeterminism, asserting that the ontology is correct manually (e.g. using SPARQL queries or the approach for small queries), or to omit the test and rely on more fine-grained tests if possible.

## Displaying the Contents of an Ontology

Writing models to a `Writer` in `TURTLE` or `RDF/XML-ABBREV` format allows you to inspect OWL ontologies more easily:

```java
OntModel model = ...; // the ontology as Apache Jena OntModel
// Writes the model to the specified file.
// Use a StringWriter and some logging call or System.print.out() to log the contents instead. 
model.write(new FileWriter("some-file.owl"), "TURTLE"); // "RDF/XML-ABBREV" can also be used
```