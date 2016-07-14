In 

    SELECT ?x WHERE {
      ?x :p :d .
      FILTER EXISTS { ?x :q :b . } }

against the graph 

    { _:c :p :d , :e :q :b }

the substitution from 18.6 ends up producing

    BGP(_:c :q :b)

when then matches against :e :q :b because the _:c can be mapped to :e by
the RDF instance mapping that is part of pattern instance mappings in
18.3.1.

This appears to diverge from expectations that users have and diverges from SPARQL implementations, where the substituted blank node acts like a constant instead of a variable.


Proposed Solution:  Expectations and behaviours act as if the multiset

    { { ( ?x, _:c ) } }

is joined to the result of evaluating the unsubstituted BGP.  This leads to a solution where EXISTS is defined as injecting a single-element multiset of the solution mapping at the beginning of the argument to EXISTS.
