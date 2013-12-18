Kundera can now be used with [JPA2.1](https://java.net/projects/jpa-spec/).
The support is not enabled over trunk as of now, however the specific supporting code can be accessed over  [Kundera's repository](http://kundera.googlecode.com/svn/maven2/maven-repo-release).

An example of same 

`
<repository>
    <id>kundera-missing</id>
     <name>Kundera Public Missing Resources Repository</name>
     <url>http://kundera.googlecode.com/svn/maven2/maven-repo-release</url>
     <releases>
        <enabled>true</enabled>
    </releases>
   <snapshots>
     <enabled>true</enabled>
   </snapshots>
</repository>
 `
And add it as a dependency (e.g. for Cassandra)
`
<dependency>
  <groupId>com.impetus.client</groupId>
  <artifactId>kundera-cassandra-jpa2.1</artifactId>
  <version>0.1</version>
</dependency>
`