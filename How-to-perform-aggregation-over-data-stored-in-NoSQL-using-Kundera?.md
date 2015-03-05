From Kundera 2.15.1 onwards, aggregation query can also be executed over the data stored in different NoSQL datastores (_For now this support is enabled in Cassandra_) 


## Why aggregations are needed?

Aggregations enables basic numerical operations to be directly performed over the field values. However, most of the NoSQL datastores do not provide this support. By using Kundera along with Elasticsearch as indexing data store you can perform these operations.

## Supported operations

1. Max
2. Min
3. Sum
4. Average
 
## How to execute aggregated query? 
Following are the steps to perform aggregations over data stored in NoSQL.

1. Specify the indexer in the persistence unit:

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

2. Specify the fields in  @IndexCollection on which aggregation need to be performed.
 
```
@IndexCollection(columns = { @com.impetus.kundera.index.Index(name = "price") })
public class Product
{
     @Column(name = "Price")
     private int price;
}
```
3. Now aggregations can be performed on the price field, below are the query examples. 

## Examples: 
 
To find minimum value in Price column 

```
String minQuery = "Select min(p.price) from Product p";

Query query = em.createQuery(minQuery);
List resultList = query.getResultList();
```
resultList contains the minimum value of price 

To find maximum value in Price column

```
String maxQuery = "Select max(p.price) from Product p";

Query query = em.createQuery(maxQuery);
List resultList = query.getResultList();
```
resultList contains the maximum value of price

Similarly, to find average and sum below query can be used.

```
String sumQuery = "Select sum(p.price) from Product p";

String avgQuery = "Select avg(p.price) from Product p";
```