We are going to give an example on persisting an object into Cassandra. But you are free to choose your own favourite data-store. (HBase and MongoDB are other two options in Kundera as of now.)

## Set up Cassandra server

   We're not going to delve into this as we assume you already have Cassandra server up and running on your machine. If not, there is a [pretty good link](http://wiki.apache.org/cassandra/GettingStarted) to help you out. (This example assumes your cassandra server version is 0.8.x)

## Download and include Kundera Jar

   You can either download kundera-cassandra-2.0.4-jar-with-dependencies.jar [from here](https://github.com/impetus-opensource/Kundera/wiki/Kundera-releases) or from maven repository by including below code snippet into you pom.xml. 

### Repository Section:

<pre>
<code>
<repository>
   <id>kundera-missing</id>
   <name>Kundera Public Missing Resources Repository</name>
   <url>http://kundera.googlecode.com/svn/maven2/maven-missing-resources</url>
   <releases>
     <enabled>true</enabled>
   </releases>
   <snapshots>
     <enabled>true</enabled>
   </snapshots>
</repository>
<repository>
   <id>riptano</id>
   <name>riptano</name>
   <url>http://mvn.riptano.com/content/repositories/public</url>
</repository>
</code>
</pre>

### Dependency Section:

<pre>
<code>
<dependency>
   <groupId>com.impetus.client</groupId>
   <artifactId>kundera-cassandra</artifactId>
   <version>2.0.4</version>
</dependency>
</code>
</pre>

## Write persistence.xml file

<pre>
<code>
<persistence xmlns="http://java.sun.com/xml/ns/persistence" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://java.sun.com/xml/ns/persistence
	http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd"
	version="2.0">
	<persistence-unit name="cassandra_pu">
		<provider>com.impetus.kundera.KunderaPersistence</provider>		
		<properties>			
			<property name="kundera.nodes" value="localhost"/>
			<property name="kundera.port" value="9160"/>
			<property name="kundera.keyspace" value="KunderaExamples"/>
			<property name="kundera.dialect" value="cassandra"/>
			<property name="kundera.client" value="Pelops"/>
			<property name="kundera.cache.provider.class" value="com.impetus.kundera.cache.ehcache.EhCacheProvider"/>
            <property name="kundera.cache.config.resource" value="/ehcache-test.xml"/>   				
		</properties>		
	</persistence-unit>
</persistence>
</code>
</pre>

## Write Entity class

<pre>
<code>
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.Id;
import javax.persistence.Table;

@Entity
@Table(name = "users", schema = "KunderaExamples@cassandra_pu")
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

    public User()
    {
    }

    public String getUserId()
    {
        return userId;
    }
    public void setUserId(String userId)
    {
        this.userId = userId;
    }
    public String getFirstName()
    {
        return firstName;
    }
    public void setFirstName(String firstName)
    {
        this.firstName = firstName;
    }
    public String getLastName()
    {
        return lastName;
    }
    public void setLastName(String lastName)
    {
        this.lastName = lastName;
    }
    public String getCity()
    {
        return city;
    }
    public void setCity(String city)
    {
        this.city = city;
    } 
}
</pre>
</code>



## Moment of Truth!

Create Keyspace and Column family in cassandra

<pre>
<code>
amresh@impetus-ubuntu:/usr/local/apache-cassandra-0.8.2/bin$ ./cassandra-cli --host localhost --port 9160
Connected to: "Test Cluster" on localhost/9160
Welcome to the Cassandra CLI.
Type 'help;' or '?' for help.
Type 'quit;' or 'exit;' to quit.
[default@unknown]create keyspace KunderaExamples;
[default@unknown]use KunderaExamples;
[default@KunderaExamples]create column family users;
</code>
</pre>

Run this program. If it throws any error, check our "troubleshooting":https://github.com/impetus-opensource/Kundera/wiki/Troubleshooting section. If you are stuck somewhere, you can raise your issue on kundera-discuss@googlegroups.com or "here":https://github.com/impetus-opensource/Kundera/issues

<pre>
<code>
import javax.persistence.EntityManager;
import javax.persistence.EntityManagerFactory;
import javax.persistence.Persistence;

public class KunderaExample
{
    public static void main(String[] args)
    {
        User user = new User();
        user.setUserId("0001");
        user.setFirstName("John");
        user.setLastName("Smith");
        user.setCity("London");
        
        EntityManagerFactory emf = Persistence.createEntityManagerFactory("cassandra_pu");
        EntityManager em = emf.createEntityManager();
        
        em.persist(user);
        em.close();        
    }
}
</code>
</pre>


Validate the persisted data from cassandra-cli.

<pre>
<code>
[default@unknown] use KunderaExamples;
Authenticated to keyspace: KunderaExamples
[default@KunderaExamples] list users;
Using default limit of 100
-------------------
RowKey: 30303031
=> (column=63697479, value=4c6f6e646f6e, timestamp=1323547563041)
=> (column=66697273745f6e616d65, value=4a6f686e, timestamp=1323547563041)
=> (column=6c6173745f6e616d65, value=536d697468, timestamp=1323547563041)
</code>
</pre>


[[Home]]