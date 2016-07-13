The evalution of exists in 18.6 is only defined for graph patterns.

In

    SELECT ?x WHERE {
      ?x :p :c .
      FILTER EXISTS { SELECT ?y { ?y :q :c . } } }

the argument to exists ends up being a ToMultiSet, which is not listed under
"Graph Pattern" in the table of SPARQL algebra symbols in 18.2.

In

    SELECT ?x WHERE {
      ?x :p :c .
      FILTER EXISTS { VALUES ( ?y ) { ( :d ) } } }

the argument to exists ends up being a multiset, which is not specified as
being in the SPARQL algebra at all.

The argument to exists is not explicitly listed as a "Graph Pattern" when
the argument to EXISTS is a GroupGraphPattern containing just a SubQuery or
just an InlineData.  Here the join is simplified away by section 18.2.2.8
leaving a construct in the SPARQL algebra that is not listed as a graph
pattern symbol, ToMultiSet or a multiset, respectively.  An example of where
this happens (but not at the top level of an EXISTS) is the last example of
18.2.3.

Example tests (with other problems) in
https://github.com/pfps/rdf-tests/blob/gh-pages/sparql11/data-sparql11/exists/manifest.ttl
- 
existsSubQuery10
existsValues01
