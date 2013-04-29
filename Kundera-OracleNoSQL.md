[OracleNoSQL](http://www.oracle.com/technetwork/products/nosqldb/overview/index.html) is a distributed key-value database. Kundera supports OracleNoSQL (alongwith Redis, which is also a key-value database).

## Entity to Key-Value store mapping 

Kundera, being a JPA [object-mapper](https://github.com/impetus-opensource/Kundera/wiki/Object-mapper), maps entity class instances with data storage structure provided in underlying database. 

Below is a simplified depiction of entity class to key-value pair mapping mechanism adopted by Kundera:
(This is a result of saving Person entity with personId, personName and age fields set to "1", "John Smith" and 32 respectively).

![Entity-KV Store Mapping](https://docs.google.com/uc?id=0Bw5c4oycbYfdSzI3VWU5dUpLazg)

### Points worth noting:
1. Schema name defined in entity class is mapped to KV Store name.
2. Table name and ID column value constitute major key.
3. Rest of the column names are stored as minor keys.
4. Value of columns are stored as byte array values. 

## Configuration

All you have to do is to define persistence unit in persistence.xml file as shown below:

```
      <persistence-unit name="oracle_nosql_pu">
		<provider>com.impetus.kundera.KunderaPersistence</provider>
		<properties>
			<property name="kundera.nodes" value="localhost" />
			<property name="kundera.port" value="5000" />
			<property name="kundera.client.lookup.class"
				value="com.impetus.client.oraclenosql.OracleNoSQLClientFactory" />
			<property name="kundera.keyspace" value="HR_Store" />
			<property name="kundera.dialect" value="kvstore" />
			<property name="kundera.client" value="kvstore" />
			<property name="kundera.cache.provider.class"
				value="com.impetus.kundera.cache.ehcache.EhCacheProvider" />
			<property name="kundera.cache.config.resource" value="/ehcache-test.xml" />       
			<property name="kundera.indexer.class"
			value="com.impetus.client.oraclenosql.index.OracleNoSQLInvertedIndexer" />
		</properties>
	</persistence-unit>
```

## CRUD

Insert, Find, Update and Remove operations are pure-JPA and are straightforward.

```
        Person person = new Person();
        person.setPersonId("1");
        person.setPersonName("John Smith");
        person.setAge(32);
        
        EntityManagerFactory emf = Persistence.createEntityManagerFactory("oracle_nosql_pu");
        EntityManager em = emf.createEntityManager();
        
        //Insert data
        em.persist(person);
        
        em.clear();   //Clear cache before finding record
        
        //Search for data
        Person peronFound = em.find(Person.class, "1");        
        
        //Update data
        person.setAge(33);
        em.merge(person);
        
        //Delete data
        em.remove(person);
        
        em.close();
        emf.close();
```





More content coming soon...