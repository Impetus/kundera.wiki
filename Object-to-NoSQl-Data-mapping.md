### Objects in Kundera : 

Kundera is a ORM tool for NoSQL databases. It is a JPA compliant object mapping solution for several NoSQL databases. Objects in Kundera are maintained in form of Entities and are recognized via JPA annotations.

### Data Storage in different datastores :

### Cassandra : 
### How Kundera Maps objects with data in Cassandra ?
Kundera maps data in cassandra or any other datastore seamlessly.

**Entity to Table Mapping :**
Each table has an equivalent entity.
Columns map to the attributes.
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


**Composite/Compound Key in Cassandra**:

Cassandra provides support of [composite key](http://www.datastax.com/docs/1.1/ddl/column_family#composite-columns) via CQL3.0. To use Kundera with composite key support over Cassandra, we need to make sure order of fields defined in embeddable entity(e.g. CompoundKey) should be same as while creating column family script. For example:
```
CREATE TABLE users (
    user_id varchar,
    first_name varchar,
    last_name varchar,
    city varchar,
    PRIMARY KEY (user_id, first_name));
```
Here order is user_id, first_name. user_id can be termed as partition key and first_name is "cluster/remaining key".

So to ensure ordering, while defining embeddable entity within Kundera, it must be in same order. For example:
```
@Embeddable
public class CassandraCompoundKey
{
    @Column private String user_id,;             ====> {partition key}
    @Column private String first_name;           ====> {cluster/remaining key}

```
 

**Secondary Indexes**
```
@Entity
@Table
@IndexCollection(columns = { @Index(name = "likedBy"), @Index(name = "income"), @Index(name = "settlementDate"),
        @Index(name = "dateSet"), @Index(name = "and"), @Index(name = "between"), @Index(name = "or") })
public class Property
{
    @Id
    private String id;

    @Column
    private String likedBy;

    @Column
    private String income;

    @Column
    private String settlementDate;

    @Column
    private String dateSet;

    @Column
    private String and;

    @Column
    private String between;

    @Column
    private String or;

    @Column
    private String set;
```
```
CREATE TABLE tests (
  key text PRIMARY KEY,
  "and" text,
  between text,
  "dateSet" text,
  income text,
  "likedBy" text,
  or text,
  "set" text,
  "settlementDate" text
);

CREATE INDEX Property_and_idx ON tests ("and");
CREATE INDEX Property_between_idx ON tests (between);
CREATE INDEX Property_dateSet_idx ON tests ("dateSet");
CREATE INDEX Property_income_idx ON tests (income);
CREATE INDEX Property_likedBy_idx ON tests ("likedBy");
CREATE INDEX Property_or_idx ON tests (or);
CREATE INDEX Property_settlementDate_idx ON tests ("settlementDate");

```

**Embedding as super columns**

 

**Native CQL3 to object mapping**
**Relation Mapping in Kundera and Cassandra :**

An Employee entity to be persisted in cassandra using Kundera
```
@Entity
public class EmployeeInfo
{
    @Id
    @Column(name = "UserID")
    @TableGenerator(name = "id_gen", allocationSize = 1, initialValue = 1)
    @GeneratedValue(generator = "id_gen", strategy = GenerationType.TABLE)
    private Long userid;
    
    @ManyToOne(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    @JoinColumn(name = "address_id")
    private EmployeeAddress address;

```

Cassandra Equivalent :
```
CREATE TABLE "EmployeeInfo" (
  key bigint PRIMARY KEY,
  address_id bigint
) ;

CREATE INDEX EmployeeInfo_address_id_idx ON "EmployeeInfo" (address_id);

```
Employee's address entity to be persisted in cassandra using Kundera
```
@Entity
public class EmployeeAddress
{

    @Id
    @Column(name = "RegionID")
    @TableGenerator(name = "id_gen", allocationSize = 1, initialValue = 1)
    @GeneratedValue(generator = "id_gen", strategy = GenerationType.TABLE)
    private Long address;
    
    @Column(name="street")
    private String street;
```

Cassandra Equivalent :
```
CREATE TABLE "EmployeeAddress" (
  key bigint PRIMARY KEY,
  street text
) ;

```

**Persisting the data using Kundera :**

```
 EntityManager em = emf.createEntityManager();
 EmployeeInfo emp_info = new EmployeeInfo();
 EmployeeAddress address_info = new EmployeeAddress();
 address_info.setStreet("street");
 emp_info.setAddress(address_info);
 em.persist(emp_info);
```

**Objects stored in Cassandra :**

select * from "EmployeeInfo";
```
 key | address_id
-----+------------
   1 |          1
```

select * from "EmployeeAddress";
```
 key | street
-----+-----------
   1 | newStreet

```

**What goes behind?**

When you call persist on an employee object :
```
em.persist(emp_info);
```
![Flow Diagram](images/cassandra_kundera.png)