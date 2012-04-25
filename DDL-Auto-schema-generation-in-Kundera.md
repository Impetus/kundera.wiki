## Introduction
In Kundera, we have taken inspiration from Hibernate to develop auto schema generation.
Like hibernate, Kundera also has four option for auto schema generation. They are: create, create-drop, update and validate.

## Scope
Best use of kundera auto schema is in test cases, because before running test cases, we would usually want schema to be created automatically before test cases are run. You can use this property in development also.

## Options
You need not worry about how to generate column family and tables in cassandra and hbase like noSql data stores, just use kundera and put a property named "kundera_ddl_auto_prepare" under <property></property> tag inside your persistence unit. 

Possible options are:

**1. create:** It will first drop table if exist, then  create table.
```
<property name="kundera_ddl_auto_prepare" value="create" />
```

**2. create-drop:** First it will drop table if exist, then  create table and at last if you close emf ,then it will drop the created table.

```
<property name="kundera_ddl_auto_prepare" value="create-drop" />
```

**3. update:** It will update table if exist, else it would create table.

```
<property name="kundera_ddl_auto_prepare" value="update" />
```

**4. validate:** It validates your entity to existing table,  if not matched, throws error.

```
<property name="kundera_ddl_auto_prepare" value="validate" />
```

**Note:** If you want to generate secondary indexes on entity columns, you have to specify this using annotation 
@Index at entity class with attribute (index = true ,columns = {name of columns})

## How to use

### persistence.xml

```
<?xml version="1.0" encoding="UTF-8" ?>
<persistence xmlns="http://java.sun.com/xml/ns/persistence"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://java.sun.com/xml/ns/persistence https://raw.github.com/impetus-opensource/Kundera/Kundera-2.0.4/kundera-core/src/test/resources/META-INF/persistence_2_0.xsd"
	version="2.0">
<persistence-unit name="cassandra">
		<provider>com.impetus.kundera.KunderaPersistence</provider>
		<properties>
			<property name="kundera.nodes" value="localhost" />
			<property name="kundera.port" value="9160" />
			<property name="kundera.keyspace" value="KunderaExamples" />
			<property name="kundera.dialect" value="pelops" />
			<property name="kundera.client.lookup.class"
				value="com.impetus.client.cassandra.pelops.PelopsClientFactory" />
			<property name="kundera.cache.provider.class"
				value="com.impetus.kundera.cache.ehcache.EhCacheProvider" />
			<property name="kundera.cache.config.resource" value="/ehcache-test.xml" />
			<property name="kundera_ddl_auto_prepare" value="create" />‪​
		</properties>
	</persistence-unit>
</persistence>
```

### Entity Class

```
@Entity
@Table(name = "PERSONNEL", schema = "KunderaExamples@cassandra")
@Index(index = true, columns = { "PERSON_NAME", "AGE" })
public class Personnel
{
    @Id
    @Column(name = "PERSON_ID")
    private String personId;

    @Column(name = "PERSON_NAME")
    private String personName;

    @Column(name = "AGE")
    private Integer age;

    @Column(name = "HEIGHT")
    private Integer height;

    // getters and setters.
}
```

### Example Program

```
    public static void main(String[] args)
    {
        EntityManagerFactory emf = Persistence.createEntityManagerFactory("cassandra");

        EntityManager em = emf.createEntityManager();
        Personnel person = new Personnel();
        person.setAge(23);
        person.setPersonName("Kuldeep Mishra");
        person.setPersonId("12345");
        person.setHeight(176);
        em.persist(person);
        em.close();
        emf.close();
    }
```



[[Home]]