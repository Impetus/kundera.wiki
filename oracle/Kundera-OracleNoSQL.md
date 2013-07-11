[OracleNoSQL](http://www.oracle.com/technetwork/products/nosqldb/overview/index.html) is a distributed key-value database. Kundera supports OracleNoSQL (alongwith [Redis](https://github.com/impetus-opensource/Kundera/wiki/Kundera-over-Redis), which is also a key-value database).

You can download latest version of OracleNoSQL from [here](http://www.oracle.com/technetwork/products/nosqldb/downloads/index.html). 

**Installation** of OracleNoSQL is very easy. Just unzip kv-xx-n.n.n.zip or kv-xx-n.n.n.tar.gz file on your machine, change directory to unzipped folder and run below command from console:

```
java -jar lib/kvstore.jar kvlite -store storeName
```

Where "storeName" is the name of KV store you are going to create/ use.

Next, we'are going to explain How to use Kundera to read/ write data into OracleNoSQL.

(OracleNoSQL documentation is available [here](http://www.oracle.com/technetwork/products/nosqldb/documentation/index.html)).

<table border="0">
<tr>
<td width="300" align="left"></td>
<td width="400" align="center"><a href="https://github.com/impetus-opensource/Kundera/wiki/Kundera-OracleNoSQL">Home</a></td>
<td width="300" align="right"><a href="https://github.com/impetus-opensource/Kundera/wiki/Entity-to-Key-Value-store-mapping">Next</a></td>
</tr>
</table>