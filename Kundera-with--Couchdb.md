### Couchdb

***

[Redis](http://redis.io/) is an open-source, networked, in-memory, key-value data store. Redis provides support for following data types:
* String
* List of string
* Set of string
* Sorted set of string
* HashSet of string

## JPA Way
As a JPA provider, Kundera provides support for Redis. It allows to perform CRUD and query operation over Redis in jpa way. Let's look into how to use Kundera over Redis as database.

* **Entity**
```
*/
@Entity
public class PersonCouchDB
{

    /** The person id. */
    @Id
    @Column(name = "PERSON_ID")
    private String personId;

    /** The person name. */
    @Column(name = "PERSON_NAME")
    private String personName;

    /** The age. */
    @Column(name = "AGE")
    private Integer age;
  // setters and getters. 
}


```

### **Persistence unit configuration**
```
 <persistence-unit name="couchdb_pu">
                <provider>com.impetus.kundera.KunderaPersistence</provider>
                <properties>
                        <property name="kundera.nodes" value="localhost" />
                        <property name="kundera.port" value="5984" />
                        <property name="kundera.keyspace" value="couchdatabase" />
                        <property name="kundera.dialect" value="couchdb" />
                        <property name="kundera.client" value="couchdb" />
                        <property name="kundera.ddl.auto.prepare" value="create" />
                        <property name="kundera.client.lookup.class"
                                value="com.impetus.client.couchdb.CouchDBClientFactory" />
                        <property name="kundera.cache.provider.class"
                                value="com.impetus.kundera.cache.ehcache.EhCacheProvider" />
                        <property name="kundera.cache.config.resource" value="/ehcache-test.xml" />
                </properties>
        </persistence-unit>

</persistence>
```

### CRUD

```

       EntityManagerFactory emf = Persistence.createEntityManagerFactory("couchdb_pu");
        EntityManager em = emf.createEntityManager();
     
        //create object. 
        final String originalName = "kunldeep";
        PersonRedis object = new PersonCouchDB();
        object.setAge(32);
        object.setPersonId(ROW_KEY);
        object.setPersonName(originalName);

        em.persist(object); // persist object.
        PersonRedis result = (PersonRedis) em.find(PersonRedis.class, ROW_KEY);

```
### Query
* **Find by key**
```
       EntityManagerFactory emf = Persistence.createEntityManagerFactory("redis_pu");
        EntityManager em = emf.createEntityManager();

        // find by key.
        String findById = "Select p from PersonRedis p where p.personId=:personId";
        Query query = em.createQuery(findById);
        query.setParameter("personId", ROW_KEY);
        results = query.getResultList();
```
* **Find by key and now row key**
```
 // Find by key and now row key
       EntityManagerFactory emf = Persistence.createEntityManagerFactory("redis_pu");
        EntityManager em = emf.createEntityManager();

        String findByAge = "Select p from PersonRedis p where p.age=:age";
        Query query = em.createQuery(findByAge);
        query.setParameter("age", 32);
        results = query.getResultList();
```

* **Between clause**
```
 // Between clause over rowkey
        String findIdByBetween = "Select p from PersonRedis p where p.personId between :min AND :max";
        query = em.createQuery(findIdByBetween);
        query.setParameter("min", ROW_KEY);
        query.setParameter("max", ROW_KEY + 1);

        results = query.getResultList();
```
* Please refer [RedisQueryTest](https://github.com/impetus-opensource/Kundera/blob/trunk/kundera-redis/src/test/java/com/impetus/client/RedisQueryTest.java) for more details over JPA query support.

**_You may also refer [junits](https://github.com/impetus-opensource/Kundera/tree/trunk/kundera-redis/src/test/java/com/impetus/client) for more examples._**

### Under the hood
Kundera relies on Hashset for storing entity and builds inverted indexes of non key fields and store them as sorted set to provide JPQL support over non key fields.
