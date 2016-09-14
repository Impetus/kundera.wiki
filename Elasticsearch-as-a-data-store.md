Being a JPA provider, Kundera provides support for Elasticseach. 

Kundera Elasticsearch mapping -


JPA attribute | Elasticsearch attribute
------------- | -----------------------
Schema Name | Index Name
Table Name  | Index Type
Primary Key | Index Id


##Persistence unit configuration

	<persistence-unit name="es-pu">
		<provider>com.impetus.kundera.KunderaPersistence</provider>
		<properties>
			<property name="kundera.nodes" value="localhost" />
			<property name="kundera.port" value="9300" />
			<property name="kundera.keyspace" value="esSchema" />
			<property name="kundera.dialect" value="es" />
			<property name="kundera.client.lookup.class" value="com.impetus.client.es.ESClientFactory" />
		</properties>
	</persistence-unit>


