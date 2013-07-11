When we set below property in persistence.xml, an inverted index is built while persisting data. This is done to facilitate searching of columns/ embedded columns using JPA queries (explained in next section):

```
<property name="kundera.indexer.class"
			value="com.impetus.client.oraclenosql.index.OracleNoSQLInvertedIndexer" />
```

An illustration of inverted index built by Kundera is given below (Data is similar to Person object from the previous section):


```
/PERSON_idx/PERSON_NAME/John Smith/ - /1     ---> 1
/PERSON_idx/AGE/32/ - /1                     ---> 1
/PERSON_idx/office.officeId/L1/ - /1         ---> 1
/PERSON_idx/office.companyName/Impetus/ - /1 ---> 1
/PERSON_idx/office.location/San Jose/ - /1   ---> 1
```

<table border="0">
<tr>
<td width="300" align="left"><a href="https://github.com/impetus-opensource/Kundera/wiki/Oracle-NoSQL-Storage-of-Embedded-Objects">Previous</a></td>
<td width="400" align="center"><a href="https://github.com/impetus-opensource/Kundera/wiki/Kundera-OracleNoSQL">Home</a></td>
<td width="300" align="right"><a href="https://github.com/impetus-opensource/Kundera/wiki/OracleNoSQL-JPA-Queries">Next</a></td>
</tr>
</table>
