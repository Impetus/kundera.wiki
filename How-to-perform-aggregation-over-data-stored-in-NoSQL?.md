From Kundera 2.15.1 onwards, aggregation query can also be executed over the data stored in different NoSQL data stores


## Why aggregations are needed?

Aggregations enable basic numerical operations to be directly performed over the field values. However, most of the NoSQL data stores do not provide this support. By using Kundera along with Elasticsearch as indexing data store you can perform these operations.

## Supported operations

1. Max
2. Min
3. Sum
4. Average
 
## How to execute aggregated query? 
Following are the steps to start aggregations over data stored in NoSQL.

* Specify the indexer in the persistence unit:

```
<persistence-unit name="esIndexerTest">
        <provider>com.impetus.kundera.KunderaPersistence</provider>
        <properties>
			<property name="kundera.nodes" value="localhost" />
			<property name="kundera.port" value="9160" />
			<property name="kundera.keyspace" value="KunderaExamples" />
			<property name="kundera.dialect" value="cassandra" />
			<property name="kundera.ddl.auto.prepare" value="create" />
			<property name="kundera.client.lookup.class"
				value="com.impetus.client.cassandra.thrift.ThriftClientFactory" />
			<property name="kundera.indexer.class" value="com.impetus.client.es.index.ESIndexer"/>
		</properties>
	</persistence-unit>
```

*  Specify the fields in  @IndexCollection on which aggregation need to be performed.
 
```
@IndexCollection(columns = { @com.impetus.kundera.index.Index(name = "price") })
public class Product
{
     @Column(name = "Price")
     private int price;
}
```
*  Now aggregations can be performed on the price field, below are the query examples. 

## Examples: 
 
To find the minimum value of Price

```
String minQuery = "Select min(p.price) from Product p";

Query query = em.createQuery(minQuery);
Double output = query.getResultList().get(0);

//output is the minimum value of price.
```


To find the maximum value of Price

```
String maxQuery = "Select max(p.price) from Product p";

Query query = em.createQuery(maxQuery);
Double output = query.getResultList().get(0);

//output is the maximum value of price.
```

Similarly, to find average and sum below mentioned queries can be used.

```
String sumQuery = "Select sum(p.price) from Product p";

String avgQuery = "Select avg(p.price) from Product p";
```



For more details, please refer this test case:

https://github.com/impetus-opensource/Kundera/blob/9a1d5d9a6692803d97c2de41a1fe88cca16139d5/src/kundera-elastic-search/src/test/java/com/impetus/client/es/ESAggregationTest.java#L119


### TODO

* With 2.15.1, support is enabled with Cassandra only and will be extended to other clients also.
* Support for operations like Group by, having, order by, etc. (which can also be implemented using aggregations) will be added in subsequent release. 