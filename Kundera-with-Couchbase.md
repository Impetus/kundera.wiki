# Apache Couchbase

[Couchbase Server](https://developer.couchbase.com/documentation/server/current/introduction/intro.html) is an open source, distributed, NoSQL document-oriented database. It exposes a fast key-value store with managed cache for submillisecond data operations, purpose-built indexers for fast queries and a query engine for executing SQL-like queries.

# Support

Being a JPA provider, Kundera provides support for Couchbase.

## Mapping


Java Object | Couchbase
------------ | -------------
Database | Bucket
Table | No separate entity 
Columns | Keys of document
Object | Document


### Lets understand with an example.

Consider this `Person` Entity `TEST_DB` database.

    @Entity
    public class Person
    {
       @Id
       private String id;

       @Column
       private String name;

       @Column
       private int age;

      // setters and getters. 
    }

**Sample Java object**

    Person person = new Person();
    person.setId("101");
    person.setName("Dev");
    person.setAge(25);

**Corresponding Couchbase document**

    {
      "id": "101",
      "name": "Dev",
      "age": 25,
      "kundera_enity": "person"
    }

with primary key **`person_101`** in **`TEST_DB`** bucket.

_Did you observe an extra key `kundera_enity`_?

This key is used while JPA querying. 




### Dependency

To use it, user needs to add the following dependency in pom.xml:

    <dependency>
         <groupId>com.impetus.kundera.client</groupId>
         <artifactId>kundera-couchbase</artifactId>
         <version>${kundera.version}</version>
    </dependency>



