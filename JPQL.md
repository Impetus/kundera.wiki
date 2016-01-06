Below table lists different JPA query language constructs and whether they are supported for given datastore in Kundera.

<table border="1">
<tr>
<td align="center"><b>JPA-QL Clause</b></td>
<td align="center"><b>Cassandra</b></td>
<td align="center"><b>HBase</b></td>
<td align="center"><b>MongoDB</b></td>
<td align="center"><b>Neo4j</b></td>
<td align="center"><b>Redis</b></td>
<td align="center"><b>OracleNoSQL</b></td>
<td align="center"><b>RDBMS</b></td>
<td align="center"><b>Couchdb</b></td>
</tr>

<tr>
<td align="center">SELECT</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
</tr>

<tr>
<td align="center">UPDATE</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
</tr>

<tr>
<td align="center">DELETE</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
</tr>

<tr>
<td align="center">ORDER BY</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center">&#10004;</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center">&#10004;</td>
<td align="center">X</td>
</tr>

<tr>
<td align="center">AND</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
</tr>

<tr>
<td align="center">OR</td>
<td align="center">X (Yes with Lucene)</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">X</td>
</tr>

<tr>
<td align="center">BETWEEN</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
</tr>

<tr>
<td align="center">LIKE</td>
<td align="center">X (Yes with Lucene)</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center">&#10004;</td>
<td align="center">X</td>
</tr>


<tr>
<td align="center">IN</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center">X</td>
</tr>

<tr>
<td align="center">=</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
</tr>

<tr>
<td align="center">&gt;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
</tr>

<tr>
<td align="center">&lt;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">X</td>
</tr>

<tr>
<td align="center">&gt;=</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
</tr>

<tr>
<td align="center">&lt;=</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
<td align="center">&#10004;</td>
</tr>
</table>




### Please Note:

* Kundera supports all above query operations/ clauses on primary key attributes (@Id) and column attributes (@Column).
* Queries that contain combination for primary key attribute and columns are supported.

Examples on using JPQL can be [found here](https://github.com/impetus-opensource/Kundera/wiki/JPA-Query-Examples).


[[Home]]