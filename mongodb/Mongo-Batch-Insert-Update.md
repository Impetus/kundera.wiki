Batch insert/update is an important feature keeping NOSQL and performance in mind.

##Feature Available

Along with MongoDB, this feature is also available for Cassandra and HBase from 2.1 onwards.

##How to Use 
####Persistence.xml

 Modify persistence.xml to add a property:

`<property name="kundera.batch.size" value="5000" />`

You can configure value as required batch size.


####Order of Bulk Operation

Bulk operations can be of two types in MongoDB: 

**ORDERED:** Requests included in the bulk operations will be executed in order and will halt on the first failure.

**UNORDERED:** Requests included in the bulk operation will be executed in an undefined order, and all requests will be executed even if some fail.
Write requests included in the bulk operations will be executed in order

By default, Bulk Operation is _UNORDERED_ in Kundera-MongoDB. But you can set this to _ORDERED/UNORDERED_ using boolean true/false for a particular entityManager instance.

     em = emf.createEntityManager();
     em.setProperty(MongoDBClientProperties.ORDERED_BULK_OPERATION, true);

By default, data is saved with ACKNOWLEDGED WriteConcern. Additionally, you can also change write concern for a particular entityManager instance using: 

    em.setProperty(MongoDBClientProperties.WRITE_CONCERN, WriteConcern.UNACKNOWLEDGED);


####Flush Operation

**Implicit flush:** Based on configured value, Kundera will handle implicit flush upon reaching batch size value.

**Explicit flush:** You can flush explicitly, simply by invoking `entitymanger.flush()` method.

##Sample Example
[MongoBatchProcessorTest](https://github.com/impetus-opensource/Kundera/blob/b5c61bb727993d13085c8474019ba67e822185f2/src/kundera-mongo/src/test/java/com/impetus/client/crud/MongoBatchProcessorTest.java). 

##Under the Hood 
Kundera uses methods of `BulkWriteOperation` from `Mongo Java Driver` to perform this bulk insert & update.