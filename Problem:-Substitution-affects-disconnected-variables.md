In

    SELECT ?x WHERE {
      BIND ( :d AS ?x )
      FILTER EXISTS { BIND ( :e AS ?z )
                      SELECT ?y WHERE { ?x :p :c } } }

the substitution from 18.6 ends up producing

    Join ( Extend( BGP(), ?z :e ),
           ToMultiSet( Project( ToList( BGP( :d :p :c ) ), { ?y } ) ) )

Some, but not all, implementations diverge from the spec here.

It is unclear what the correct answer should be.