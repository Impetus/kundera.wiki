We are going to give an example on persisting an object into Cassandra. But you are free to choose your own favourite data-store. [HBase and MongoDB are the only other two options in Kundera as of now :( ]

## Set up Cassandra server
   We're not going to delve into this as we assume you already have Cassandra server up and running on your machine. If not, there is a [pretty good link](http://wiki.apache.org/cassandra/GettingStarted) to help you out. (This example assumes your cassandra server version is 0.8.x)

## Download and include Kundera Jar
   You can either download Kundera jar [from here](https://github.com/impetus-opensource/Kundera/wiki/Kundera-releases) or from maven repository by including below code snippet into you pom.xml. 

**Using Kundera with any maven project**
Step1:All you need to do is to point to kundera maven repository as given below **(under repositories section in your pom.xml)**:
<pre><code><repository>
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
</repository></code></pre>

 Step 2:
 Add dependency for Kundera (as given below) **under dependencies section**
<pre><code>
<dependency>
   <groupId>com.impetus</groupId>
   <artifactId>kundera</artifactId>
   <version>2.0.3</version>
</dependency></code></pre>

## Write Entity class

## Write persistence.xml file


## Moment of Truth!






[[Home]]