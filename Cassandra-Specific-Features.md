Kundera allows you to specify data-store specific hooks into a configuration file. You need to add below property into persistence.xml for your persistence unit. Here kundera-cassandra.properties is the name of configuration file that must be in classpath of your application:

```
<property name="kundera_client_property" value="kundera-cassandra.properties" />
```

You specify properties in this file as key-value pairs.

## Replication Factor

In order to set [replication factor](http://www.datastax.com/docs/1.0/cluster_architecture/replication), just add below line into kundera-cassandra.properties:

```
replication_factor=n
```

where 'n' is an integer number, e.g. 3
 

## Placement Strategy

For setting [placement strategy](http://answers.oreilly.com/topic/2408-replica-placement-strategies-when-using-cassandra/), add below line into kundera-cassandra.properties:

```
placement_strategy=org.apache.cassandra.locator.SimpleStrategy
```

OR

```
placement_strategy=org.apache.cassandra.locator.NetworkTopologyStrategy
```

## Counter Column Family

[Counter column families](http://wiki.apache.org/cassandra/Counters), available starting with Cassandra 0.8.0, are supported in Kundera. They are specified in kundera-cassandra.properties file as comma separated list:

```
cf_defs=<Counter column family Name>|<Default Validation Class>|<Comparator Type>
```

An example entry is:

```
cf_defs=MyCounterColumnFamily1|CounterColumnType|UTF8Type,MyCounterColumnFamily2|CounterColumnType|UTF8Type
```

Please note that <Counter column family Name> should be same as the table name specified at entity class definition, like this:

```
@Entity
@Table(name = "MyCounterColumnFamily1", schema = "KunderaExamples@cassandra_pu")
public class WebPageHitCounter
{
    @Id
    private String id;

    @Column
    private int counter;

    //getters and setters
}
```

For example on how to use this feature, refer to test class [CountersTest](https://github.com/impetus-opensource/Kundera/blob/trunk/kundera-cassandra/src/test/java/com/impetus/client/crud/countercolumns/CountersTest.java) and [SuperCountersTest](https://github.com/impetus-opensource/Kundera/blob/trunk/kundera-cassandra/src/test/java/com/impetus/client/crud/countercolumns/SuperCountersTest.java).


## Inverted Indexing