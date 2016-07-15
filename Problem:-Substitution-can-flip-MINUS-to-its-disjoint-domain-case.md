In

    SELECT ?x WHERE {
      ?x :p :c .
      FILTER EXISTS { ?x :p :c . MINUS { ?x :p :c . } } }

on the graph 

    { :d :p :c }

the substitution from 18.6 ends up producing

    Minus( BGP( :d :p :c ), BGP( :d :p :c ) )

which produces a non-empty result because the two solution mappings for the
Minus have disjoint domains and 18.5 dictates that then the result is not
empty.

Some implementations diverge from the spec here.

Desired result:

No results, because there is a variable in common between the two sides of the MINUS.