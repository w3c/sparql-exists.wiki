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

This appears to diverge from expectations that users have and diverges from SPARQL implementations.


