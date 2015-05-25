Batch insert/update is an important feature keeping NOSQL and performance in mind.

##Feature available

Along with MongoDB, this feature is also available for Cassandra and HBase from 2.1 onwards.

##How to use 
In case want to know how to use Kundera, please [refer](https://github.com/impetus-opensource/Kundera/wiki/Getting-Started-in-5-minutes).

**Persistence.xml**: Modifiy persistence.xml to add a property:

`<property name="kundera.batch.size" value="5000" />`

You can configure value as required batch size.

**Implicit flush:** Based on configured value, Kundera will handle implicit flush upon reaching batch size value.

**Explicit flush:** You can flush explicitly, simply by invoking `entitymanger.flush()` method.


##Sample Example
Please find this [testcase](https://github.com/impetus-opensource/Kundera/blob/b5c61bb727993d13085c8474019ba67e822185f2/src/kundera-mongo/src/test/java/com/impetus/client/crud/MongoBatchProcessorTest.java). 