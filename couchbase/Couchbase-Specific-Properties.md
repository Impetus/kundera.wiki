 Couchbase specific properties can be added via XML file. Add this property to `persistence.xml`

    <property name="kundera.client.property" value="kunderaCouchbaseTest.xml" />

Where `kunderaCouchbaseTest.xml` is your xml file. 


## Supported Properties

- `bucket.password` - password needed to open a particular bucket.

- `bucket.quota` - RAM quota for a particular bucket. It will be 100 MB (_by default_) if not defined. 

**Sample XML file:**

    <clientProperties>
       <datastores>
          <dataStore>
             <name>couchbase</name>
             <schemas>
                <schema>
                   <name>couchbase_db</name>
                   <properties>
                      <property name="bucket.password" value="any-password" />
                      <property name="bucket.quota" value="200" />
                   </properties>
                </schema>
             </schemas>
          </dataStore>
       </datastores>
    </clientProperties>

Refer [kunderaCouchbaseTest.xml](https://github.com/impetus-opensource/Kundera/blob/trunk/src/kundera-couchbase/src/test/resources/kunderaCouchbaseTest.xml).
