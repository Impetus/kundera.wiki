To allow end-user perform batch insert/update is an important feature keeping NOSQL and performance in mind.

### Feature available: 
Available for Cassandra/MongoDB/HBase from 2.1 onwards.

### How to use:
* In case want to know how to use Kundera, please [refer](https://github.com/impetus-opensource/Kundera/wiki/Getting-Started-in-5-minutes).

* **Persistence.xml:**
Modify persistence.xml to add a property:

``
<property name="kundera.batch.size" value="5000" />
``
* You can configure **value** as required batch size._ 

* **Implicit flush:** 
Based on configured value, Kundera will handle implicit flush upon reaching batch size value.

* **Explicit flush:**
You can flush explicitly, simply by invoking ``` entitymanger.flush()``` method.

### Sample Examples:
* [CassandraBatchProcessorTest](https://github.com/impetus-opensource/Kundera/blob/0e858ba9236318fdddef56bb547ed1b27a4a1c88/src/kundera-cassandra/cassandra-core/src/test/java/com/impetus/client/crud/batch/CassandraBatchProcessorTest.java)
* [MongoBatchProcessorTest](https://github.com/impetus-opensource/Kundera/blob/b5c61bb727993d13085c8474019ba67e822185f2/src/kundera-mongo/src/test/java/com/impetus/client/crud/MongoBatchProcessorTest.java)
* [HBaseBatchProcessorTest](https://github.com/impetus-opensource/Kundera/blob/trunk/src/kundera-hbase/kundera-hbase-v2/src/test/java/com/impetus/client/hbase/crud/HBaseBatchProcessorTest.java)


[[Home]]