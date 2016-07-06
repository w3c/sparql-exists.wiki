

<table>
<tr><hd colspan='2'>demonstrative examples</hd></tr>
<tr><td rowspan='5'>1</td>
 <tr><td>Exists with one constant</td></tr>
 <tr><td style='white-space: pre'>select * where {<br />
?s ?p ?o<br />
filter exists { ?s ?p ex:o }<br />
}</td></tr>
 <tr><td> ((((s . <http://www.example.org/s>) (o . <http://www.example.org/o>) (p . <http://www.example.org/p>)) ((s . <http://www.example.org/s>) (o . <http://www.example.org/o1>) (p . <http://www.example.org/p>)) ((s . <http://www.example.org/s>) (o . <http://www.example.org/o2>) (p . <http://www.example.org/p>))) (s o p))
</td></tr>
 <tr><td> the dataset as turtle</td></tr>

<tr><hd colspan='2'><hr /></hd></tr>

<tr><td rowspan='5'>2</td>
 <tr><td>Exists with ground triple</td></tr>
 <tr><td style='white-space: pre'>prefix ex: <http://www.example.org/><br />
select * where {<br />
?s ?p ex:o2<br />
filter exists {ex:s ex:p ex:o}<br />
}</td></tr>
 <tr><td> the intended solution as csv
</td></tr>
 <tr><td> the dataset as turtle</td></tr>
</table>