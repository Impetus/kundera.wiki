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


[[Home]]
