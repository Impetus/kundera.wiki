Kundera allows you to specify data-store specific hooks into a configuration file. You need to add below property into persistence.xml for your persistence unit. Here kundera-hbase.properties is the name of configuration file that must be in classpath of your application:

```
<property name="kundera.client.property" value="kundera-hbase.properties" />
```

You specify properties in this file as key-value pairs.

## Zookeeper host and port

```
zookeeper_host = localhost
zookeeper_port = 2181
```

## Column Family related configuration

You can specify column-family specific configurations and they will be applied on corresponding column families. Just put below comma-separated entry in kundera-hbase.properties:

```
cf_defs=<Table Name>|<Compression algorithm>|<Time to live>|<Max Version>|<min Version>
```

Possible values for Compression algorithm are: GZ, LZO, SNAPPY and NONE.


An example is:

```
cf_defs=PERSON|GZ|123456|5|2,DEPARTMENT|LZO|654321|3|1
```


An sample property file is available [here](https://github.com/impetus-opensource/Kundera/blob/trunk/kundera-hbase/src/test/resources/kundera-hbase.properties).


## Filters and Filter Lists

Kundera supports HBase [Client Request Filters](http://hbase.apache.org/book/client.filter.html) in order to perform even more granular queries. An example code snippet [from here](https://github.com/impetus-opensource/Kundera/blob/trunk/kundera-hbase/src/test/java/com/impetus/client/hbase/crud/PersonHBaseTest.java) is shown below. 

```
EntityManagerFactory emf = Persistence.createEntityManagerFactory("hbase_pu");
EntityManager em = emf.createEntityManager();

/* Returns you a map of persistence unit and Kundera Clients */ 
Map<String, Client> clients = (Map<String, Client>) em.getDelegate();

Client client = clients.get("hbase_pu");

//Create filter, it will apply on all operation on this entity manager
Filter f = new QualifierFilter();
f = new SingleColumnValueFilter("PERSON_NAME".getBytes(), "PERSON_NAME".getBytes(), CompareOp.EQUAL,
                "vivek".getBytes());
((HBaseClient) client).setFilter(f);  // Set filter in client

em.clear();    

Query q = em.createQuery("Select p from Person p");
List<Person> results = q.getResultList();   //Filter on PERSON_NAME automatically applied

em.close();
emf.close();
```

[<<< Back to Datastore Specific Configuration](https://github.com/impetus-opensource/Kundera/wiki/Data-store-Specific-Configuration)

[[Home]]