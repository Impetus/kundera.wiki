### Data Storage in different datastores :

Different NoSQL datastores have different ways of storing data which may be in form of key-value pairs, columnfamilies, document objects or graphs. The main purpose of storing data in any of this manner is to achieve better performance ,scalability and simplicity in design.
But in order to perform operations on data stored in any such fashion and leverage the benefits of a "NoSQL" database there has to be a solution which allows you to interact with that data in same old familiar way. Kundera enables you to play with such data by using specifications of JPA in same old way thus leveraging the features of these datastores with minimal learning.

### Objects in Kundera : 

Kundera is a ORM tool for NoSQL databases. It is a JPA compliant object mapping solution for several NoSQL databases. Objects in Kundera are maintained in form of Entities and are recognized via JPA annotations.

### Cassandra : 
### How Kundera Maps objects with data in Cassandra ?
Kundera maps data in cassandra or any other datastore seamlessly.

**Entity to Table Mapping :**

Each table has an equivalent entity and each column maps to an attribute of an entity.
e.g.

```
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.Id;
import javax.persistence.Table;

@Entity
public class User 
{
    @Id
    private String userId;
    
    @Column(name="first_name")
    private String firstName;
    
    @Column(name="last_name")
    private String lastName;
    
   
}
```

Equivalent in Cassandra :
```
CREATE TABLE "User" (
  key text PRIMARY KEY,
  first_name text,
  last_name text
) ;
```
Kundera facilitates using some of the key features of Cassandra with utmost ease. A brief explanation for the same can be found at the respective links below.

* [Composite/Compound key ](https://github.com/impetus-opensource/Kundera/wiki/Using-Compound-keys-with-Kundera):

* [Secondary Indexes](https://github.com/impetus-opensource/Kundera/wiki/Secondary-Index-Mapping-in-Cassandra)

* [Embedding as Super Column](https://github.com/impetus-opensource/Kundera/wiki/Embedding-as-super-columns-in-Cassandra)

* [Native CQL3 to Object Mapping](https://github.com/impetus-opensource/Kundera/wiki/Native-CQL3-to-object-mapping)



**Under the hood**

When you call persist on an object :
```
em.persist(object);
```
For further details on the mechanism of how Kundera persist an object please refer to details here.[here](https://github.com/impetus-opensource/Kundera/wiki/Architecture)