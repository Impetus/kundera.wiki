Kundera, being a JPA [object-mapper](https://github.com/impetus-opensource/Kundera/wiki/Object-mapper), maps entity class instances with data storage structure provided in underlying database. 

Below is a simplified depiction of entity class to key-value pair mapping mechanism adopted by Kundera:
(This is a result of saving Person entity with personId, personName and age fields set to "1", "John Smith" and 32 respectively).

![Entity-KV Store Mapping](https://docs.google.com/uc?id=0Bw5c4oycbYfdSzI3VWU5dUpLazg)

### Points worth noting:
1. Schema name defined in entity class is mapped to KV Store name.
2. Table name and ID column value constitute major key.
3. Rest of the column names are stored as minor keys.
4. Value of columns are stored as byte array values. 


<table border="0">
<tr>
<td width="300" align="left"><a href="https://github.com/impetus-opensource/Kundera/wiki/Kundera-OracleNoSQL">Previous</a></td>
<td width="400" align="center"><a href="https://github.com/impetus-opensource/Kundera/wiki/Kundera-OracleNoSQL">Home</a></td>
<td width="300" align="right"><a href="https://github.com/impetus-opensource/Kundera/wiki/Oracle-NoSQL-Configuration">Next</a></td>
</tr>
</table>
