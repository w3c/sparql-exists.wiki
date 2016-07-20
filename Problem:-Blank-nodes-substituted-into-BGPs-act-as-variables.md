In 

    SELECT ?x WHERE {
      ?x :p :d .
      FILTER EXISTS { ?x :q :b . } }

against the graph 

    { _:c :p :d , :e :q :b }

the substitution from 18.6 ends up producing

    BGP(_:c :q :b)

which then matches against :e :q :b because the _:c can be mapped to :e by
the RDF instance mapping that is part of pattern instance mappings in
18.3.1.  Then the result of the query is

    { { ( ?x, _:c ) } }

which does not match user expectations or SPARQL implementations that the
substituted _:c should not be subject to further mapping, and thus that the
query returns no solution mappings.

SPARQL implementations and user expectations here are difficult to meet via
substitution.  They can instead be met here by an approach where 

    { { ( ?x, _:c ) } }

is joined to the result of evaluating the unsubstituted BGP.  This leads to
a solution where EXISTS is defined as injecting a single-element multiset of
the solution mapping at the beginning of the argument to EXISTS.

