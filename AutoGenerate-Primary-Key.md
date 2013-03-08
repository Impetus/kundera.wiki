Kundera allows you to store object with generated primary key value, in NoSQL. (Currently supported for MOngoDB,HBase,Cassndra and Redis).
To enable this feature, Entities must have @GeneratedValue annotation along with @Id annotation.

Kundera supports following type of generation strategy:

1. AUTO
2. SEQUENCE
3. TABLE

## AUTO generation strategy
Only supported by MongoDB, to generate primary key using auto generation strategy your id attribute must be String type .  
### How to use AUTO generation strategy to generate primary key


```
@Entity
@Table(name = "USER", schema = "keyspace-Name@pu-name")
public class User
{
    @Id
    @GeneratedValue
    private String id;

    @Column
    private String name;

    // getter and setter
}
```

OR

```
@Entity
@Table(name = "USER", schema = "keyspace-Name@pu-name")
public class User
{
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private String id;

    @Column
    private String name;

    // getter and setter
}
```

## SEQUENCE generation strategy
Only supported by Redis client, to generate primary key using Sequence generation strategy your id attribute must be Integral type .  
### How to use AUTO generation strategy to generate primary key


```
@Entity
@Table(name = "USER", schema = "keyspace-Name@pu-name")
public class User
{
    @Id
    @SequenceGenerator(name = "seq_gen", allocationSize = 20, initialValue = 80)
    @GeneratedValue(generator = "seq_gen", strategy = GenerationType.SEQUENCE)
    private String id;

    @Column
    private String name;

    // getter and setter
}
```

OR

```
@Entity
@Table(name = "USER", schema = "keyspace-Name@pu-name")
public class User
{
    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE)
    private String id;

    @Column
    private String name;

    // getter and setter
}

```
## TABLE generation strategy
Only supported by HBase and Cassandra clients, to generate primary key using Table generation strategy your id attribute must be Integral type .
### How to use AUTO generation strategy to generate primary key


```
@Entity
@Table(name = "USER", schema = "keyspace-Name@pu-name")
public class User
{
    @Id
    @TableGenerator(name = "id_gen", allocationSize = 30, initialValue = 100)
    @GeneratedValue(generator = "id_gen", strategy = GenerationType.TABLE)
    private String id;

    @Column
    private String name;

    // getter and setter
}
```

OR

```
@Entity
@Table(name = "USER", schema = "keyspace-Name@pu-name")
public class User
{
    @Id
    @GeneratedValue(strategy = GenerationType.TABLE)
    private String id;

    @Column
    private String name;

    // getter and setter
}
```
## Note
### Identity generation strategy
 Currently not supported by any client in Kundera.