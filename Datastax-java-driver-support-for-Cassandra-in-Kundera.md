## Introduction :
Datastax java driver is client driver for Apache Cassandra  that works only with the Cassandra Query Language version 3 (CQL3) and Cassandra's binary protocol. 
You can now use Cassandra using Kundera via Datastax java driver.

## Persistence unit configuration :

````
<persistence-unit name="ds_pu">
		<provider>com.impetus.kundera.KunderaPersistence</provider>
		<properties>
			<property name="kundera.nodes" value="localhost" />
			<property name="kundera.port" value="9042" />
			<property name="kundera.keyspace" value="KunderaExamples" />
			<property name="kundera.dialect" value="cassandra" />
			<property name="kundera.ddl.auto.prepare" value="create" />
			<property name="kundera.client.lookup.class"
				value="com.impetus.kundera.client.cassandra.dsdriver.DSClientFactory" />
		</properties>
	</persistence-unit>
````


