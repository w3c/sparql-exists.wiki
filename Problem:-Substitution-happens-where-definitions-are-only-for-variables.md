In

    SELECT ?x WHERE {
      BIND ( :d AS ?x )
      FILTER EXISTS { BIND ( :e AS ?z ) { SELECT ?x { :b :p :c } } } }
the substitution from 18.6 ends up with a non-variable in the second argument
to Project
 
    Join ( Extend( BGP(), ?z, :e ) ,
           ToMultiSet( Project( ToList( BGP( :b :p :c )), { :d } ) ) )

However Project is only defined in 18.5 for variables in its second argument.

This also affects Extend, multisets, BOUND, and maybe other constructs.  It may be that each different construct requires a different solution.

***

Making these illegal is far too harsh.  

The following is a reasonable query that would become illegal.
  
   SELECT ?x WHERE {
      ?x :a :b .
      FILTER NOT EXISTS { 
        SELECT (?y AS ?x) WHERE { 
          ?y ?z ?w .
        } GROUP BY ?y ?z HAVING ( COUNT(*) > 5 )
    } }

The above query has an obvious meaning and has utility.

***

### Solution

The problem here is substitution.  The solution is, then, to define exists using something other than substitution.