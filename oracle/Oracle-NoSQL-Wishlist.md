Here is a compilation of what is not supported currently, but we would like to see them in our kitty for Kundera-OracleNoSQL soon:

1. Element Collections
2. [[Primary Key Auto generation]]
3. [[Schema Generation]]
4. Native Queries
5. [[Geospatial Persistence and Queries]]

**Also Note:**

 - Although OracleNoSQL doesn't provide transaction management, Kundera supports [JPA/ JTA transactions](https://github.com/impetus-opensource/Kundera/wiki/Transaction-Management) using its default implementation.
 - Batch operations are supported for OracleNoSQL in Kundera. For details, see: [[Batch insert update]].
 - Please use the Oracle NoSQL jars from the Oracle NoSQL distribution at http://download.oracle.com/otn-pub/otn_software/nosql-database/kv-ce-3.0.9.zip. For the convenience of those who want to build Kundera from source we have additionally placed the jars at http://kundera.googlecode.com/svn/maven2/maven-missing-resources/.
 - [[Polyglot Persistence]] of OracleNoSQL, as you may have guessed, works seamlessly with other [databases supported by Kundera](https://github.com/impetus-opensource/Kundera/wiki/Datastores-Supported).


<table border="0">
<tr>
<td width="300" align="left"><a href="https://github.com/impetus-opensource/Kundera/wiki/Oracle-NoSQL-Reading-Writing-LOBs">Previous</a></td>
<td width="400" align="center"><a href="https://github.com/impetus-opensource/Kundera/wiki/Kundera-OracleNoSQL">Home</a></td>
<td width="300" align="right"></td>
</tr>
</table>
