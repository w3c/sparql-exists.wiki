##  Permit Multiset Arguments

The [text in 18.6](http://www.w3.org/TR/2013/REC-sparql11-query-20130321/#defn_PropertyPathExpr#defn_evalExists) defines the evaluation of EXISTS for graph patterns only.

***
### Problem Statement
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

***
### Examples
Example tests (with other problems) in
https://github.com/pfps/rdf-tests/blob/gh-pages/sparql11/data-sparql11/exists/manifest.ttl :

* existsSubQuery10
 * Query: https://github.com/pfps/rdf-tests/blob/gh-pages/sparql11/data-sparql11/exists/existsSubquery10.rq
 * Data: https://github.com/pfps/rdf-tests/blob/gh-pages/sparql11/data-sparql11/exists/existsbpb.ttl
 * Result: https://github.com/pfps/rdf-tests/blob/gh-pages/sparql11/data-sparql11/exists/existsSubquery01.srx
* existsValues01
 * Query: https://github.com/pfps/rdf-tests/blob/gh-pages/sparql11/data-sparql11/exists/existsValues01.rq
 * Data: https://github.com/pfps/rdf-tests/blob/gh-pages/sparql11/data-sparql11/exists/existsbpb.ttl
 * Result: https://github.com/pfps/rdf-tests/blob/gh-pages/sparql11/data-sparql11/exists/existsValues01.srx

<ul>
 <li><h4>existsValues01</h4>
 <p>... a brief account, why the result is correct ...</p>
 <dt><dl>
  <dd>Query:<dd>
  <dt><pre>
    prefix : &lt;http://www.example.org/>
    SELECT ?x WHERE {
      ?x :p :b .
      FILTER EXISTS { VALUES (?x) { ( :c ) } }
    }</pre></dt>
 <dd>Data:</dd><dt><pre>
    @prefix : &lt;http://www.example.org/> .
    :b :p :b .<pre></dt>
 <dd>Result:</dd><dt><pre>
--------
| x    |
========
| :b   |
--------</pre></dt>
 </li>
</ul>
***
### Solution
Add wording to 18.2 indicating that ToMultiSet and multiset are to be considered as Graph Patterns for the purposes of exists. 
At the end of 18.2 (i.e., just before 18.2.1) add 
> "Elements of the SPARQL algebra whose top-level construct is in the Graph Pattern column above are considered to be graph patterns.  As well, elements of the SPARQL algebra whose top-level construct is ToMultSet are also considered to be graph patterns as are multisets of solution mappings."

PFPS version:

> query-errata-N:

> Section 18.2 Translation to the SPARQL Algebra" intro (end):

> ToMultiSet can be used where a graph pattern is mentioned below because the
> outcome of evaluating a graph pattern is a multiset.

> Multisets of solution mappings are elements of the SPARQL algebra.  Multisets
> of solution mappings count as graph patterns.



### Discussion
