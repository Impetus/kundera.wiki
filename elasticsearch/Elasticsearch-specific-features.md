##Add native Elasticseach properties

Elasticsearch specific properties can be added via xml file. 

Sample xml file (`kunderaes.xml`):


    <clientProperties>
       <datastores>
          <dataStore>
             <name>elasticsearch</name>
             <connection>
                <properties>
                   <property name="client.transport.sniff" value="true" />
                   <property name="discovery.zen.ping.multicast.enabled" value="false" />
                   <property name="discovery.zen.ping.unicast.enabled" value="true" />
                   <property name="discovery.zen.multicast.enabled" value="false" />
                   <property name="discovery.zen.unicast.enabled" value="true" />
                </properties>
             </connection>
          </dataStore>
       </datastores>
    </clientProperties>


Add this property in `persistence.xml` 

    <property name="kundera.client.property" value="kunderaes.xml" />

_**Note:** Make sure client property xml file reside in the classpath._ 


##Refresh Elasticsearch indexes immediately after addition of new Data


By default, indexes in Elasticsearch are not updated immediately after insertion of data. So count/find query just after insertion of data may lead to wrong results.

We added a property to update indexes immediately. If user has a usecase to search on newly added data immediately after addition of it, this entity manager level property can be used.

    em.setProperty("es.refresh.indexes", true);

Check [testcase](https://github.com/impetus-opensource/Kundera/blob/c645d7f7e949a0e9f9b06b010e527725a4b0a3d2/src/kundera-elastic-search/src/test/java/com/impetus/client/es/CRUDTestWithRefreshedIndexes.java) for more details.