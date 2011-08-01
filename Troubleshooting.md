1. I get the following exception while starting Cassandra.

ERROR 12:29:45,253 Exception encountered during startup.
java.lang.RuntimeException: Could not inflate CFMetaData for {"keyspace": "L", "name":
"TI", "column_type": "Standard", "comparator_type": "lucandra.VIntType", "subcomparator
_type": null, "comment": "Stores term information with indexName/field/term as composit
e key", "row_cache_size": 0.0, "key_cache_size": 0.0, "read_repair_chance": 1.0, "gc_gr
ace_seconds": 864000, "default_validation_class": "org.apache.cassandra.db.marshal.Byte
sType", "min_compaction_threshold": 4, "max_compaction_threshold": 32, "row_cache_save_
period_in_seconds": 0, "key_cache_save_period_in_seconds": 14400, "memtable_flush_after
_mins": 1440, "memtable_throughput_in_mb": 15, "memtable_operations_in_millions": 0.070
3125, "id": 1004, "column_metadata": []}
        at org.apache.cassandra.config.CFMetaData.inflate(CFMetaData.java:404)
        at org.apache.cassandra.config.KSMetaData.inflate(KSMetaData.java:137)
        at org.apache.cassandra.db.DefsTable.loadFromStorage(DefsTable.java:99)
        at org.apache.cassandra.config.DatabaseDescriptor.loadSchemas(DatabaseDescripto
r.java:462)
        at org.apache.cassandra.service.AbstractCassandraDaemon.setup(AbstractCassandra
Daemon.java:140)
        at org.apache.cassandra.service.AbstractCassandraDaemon.activate(AbstractCassan
draDaemon.java:317)
        at org.apache.cassandra.thrift.CassandraDaemon.main(CassandraDaemon.java:79)
Caused by: org.apache.cassandra.config.ConfigurationException: Unable to find abstract-
type class 'lucandra.VIntType'
        at org.apache.cassandra.utils.FBUtilities.classForName(FBUtilities.java:508)
        at org.apache.cassandra.utils.FBUtilities.getComparator(FBUtilities.java:474)
        at org.apache.cassandra.config.DatabaseDescriptor.getComparator(DatabaseDescrip
tor.java:681)
        at org.apache.cassandra.config.CFMetaData.inflate(CFMetaData.java:395)
        ... 6 more
Exception encountered during startup.
java.lang.RuntimeException: Could not inflate CFMetaData for {"keyspace": "L", "name":
"TI", "column_type": "Standard", "comparator_type": "lucandra.VIntType", "subcomparator
_type": null, "comment": "Stores term information with indexName/field/term as composit
e key", "row_cache_size": 0.0, "key_cache_size": 0.0, "read_repair_chance": 1.0, "gc_gr
ace_seconds": 864000, "default_validation_class": "org.apache.cassandra.db.marshal.Byte
sType", "min_compaction_threshold": 4, "max_compaction_threshold": 32, "row_cache_save_
period_in_seconds": 0, "key_cache_save_period_in_seconds": 14400, "memtable_flush_after
_mins": 1440, "memtable_throughput_in_mb": 15, "memtable_operations_in_millions": 0.070
3125, "id": 1004, "column_metadata": []}
        at org.apache.cassandra.config.CFMetaData.inflate(CFMetaData.java:404)
        at org.apache.cassandra.config.KSMetaData.inflate(KSMetaData.java:137)
        at org.apache.cassandra.db.DefsTable.loadFromStorage(DefsTable.java:99)
        at org.apache.cassandra.config.DatabaseDescriptor.loadSchemas(DatabaseDescripto
r.java:462)
        at org.apache.cassandra.service.AbstractCassandraDaemon.setup(AbstractCassandra
Daemon.java:140)
        at org.apache.cassandra.service.AbstractCassandraDaemon.activate(AbstractCassan
draDaemon.java:317)
        at org.apache.cassandra.thrift.CassandraDaemon.main(CassandraDaemon.java:79)
Caused by: org.apache.cassandra.config.ConfigurationException: Unable to find abstract-
type class 'lucandra.VIntType'
        at org.apache.cassandra.utils.FBUtilities.classForName(FBUtilities.java:508)
        at org.apache.cassandra.utils.FBUtilities.getComparator(FBUtilities.java:474)
        at org.apache.cassandra.config.DatabaseDescriptor.getComparator(DatabaseDescrip
tor.java:681)
        at org.apache.cassandra.config.CFMetaData.inflate(CFMetaData.java:395)
        ... 6 more

Solution: Kundera uses Solandra for indexing entity fields. If you are using standalone Cassandra server, solandra requires that you put solandra Jar into Cassandra lib folder. So, you have to put solandra-UNKNOWN.jar file (found in Kundera dependency) into <cassandra home>/lib folder.

