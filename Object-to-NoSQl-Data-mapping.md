### Objects in Kundera : 

Kundera is a ORM tool for NoSQL databases. It is a JPA compliant object mapping solution for several NoSQL databases. Objects in Kundera are maintained in form of Entities and are recognized via JPA annotations.

### Data Storage in different datastores :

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
    
    @Column(name="city")
    private String city;    
}
```
Kundera facilitates using some of the key features of Cassandra with utmost ease. A brief explanation for the same can be found at the respective links below.

* [Composite/Compound key in Cassandra](https://github.com/impetus-opensource/Kundera/wiki/Composite--Compound-key-in-Cassandra):

* [Secondary Indexes in Cassandra](https://github.com/impetus-opensource/Kundera/wiki/Secondary-Index-Mapping-in-Cassandra)

* [Embedding as Super Column](https://github.com/impetus-opensource/Kundera/wiki/Embedding-as-super-columns-in-Cassandra)

* [Native CQL3 to Object Mapping](https://github.com/impetus-opensource/Kundera/wiki/Native-CQL3-to-object-mapping)



**What goes behind?**

When you call persist on an employee object :
```
em.persist(emp_info);
```
![Flow Diagram](images/cassandra_kundera.png)