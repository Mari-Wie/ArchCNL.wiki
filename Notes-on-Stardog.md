This page contains some advice and best practices regarding Stardog

## Context 

Stardog takes a `context` parameter when establishing a connection. The ontology data is stored in a named RDF graph. The `context` is the name of this graph. It must be a valid URI. Example: If `context` is set to `http://my-graph`, all data stored in the DB will be contained in a graph named `http://my-graph`.

## SPARQL: `GRAPH ?g {<statements>}`

The example queries in the `SPARQL-queries` directory look like this:

```
PREFIX foo bar
# ...

SELECT ?x 
WHERE {
  GRAPH ?g {  # <-- what is this?
    # statements
    # ...
  }
}
```

Each RDF file can contain up to one unnamed/default graph and an arbitrary number of named graphs. A query *without* `GRAPH ?g` (e.g. the one below) is executed *only on named graphs*. A query *with* the `WHERE ?g` phrase like the one above is executed *only on named graphs*. Because ArchCNL stores its results in a named graph (see section on Stardog's context), the `GRAPH ?g` phrase is required, or else the query will not work as intended. In some cases (such as some integration tests as of 2021-06-18), however, unnamed graphs are queried. Thus, you might encounter some queries without the `GRAPH ?g` phrase. Refer to the W3 documentation of RDF graphs and SPARQL queries for more details.

```
PREFIX foo bar
# ...

SELECT ?x 
WHERE {
  # no GRAPH ?g here

  # statements
  # ...
}
```