**Latest stable release is: Kundera 2.3.**

Kundera uses maven as build tool, so build process is not at all difficult. You can download Kundera packaged jar, use it in your maven project or build from source.

## 1. Download Jars
Depending upon underlying data-store(s) you are using in your application, you can download Kundera dependency jars from here:

1. [kundera-cassandra-2.3-jar-with-dependencies.jar](https://github.com/downloads/impetus-opensource/Kundera/kundera-cassandra-2.2-jar-with-dependencies.jar)
2. [kundera-hbase-2.3-jar-with-dependencies.jar](https://github.com/downloads/impetus-opensource/Kundera/kundera-hbase-2.3-jar-with-dependencies.jar)
3. [kundera-mongo-2.3-jar-with-dependencies.jar](https://github.com/downloads/impetus-opensource/Kundera/kundera-mongo-2.3-jar-with-dependencies.jar)
4. [kundera-rdbms-2.3-jar-with-dependencies.jar](https://github.com/downloads/impetus-opensource/Kundera/kundera-rdbms-2.3-jar-with-dependencies.jar)
5. [kundera-rest-2.3-jar-with-dependencies.jar](https://github.com/downloads/impetus-opensource/Kundera/kundera-rest-2.3-jar-with-dependencies.jar)


## 2. Using Kundera with any maven project

### Repository Section

All you need to do is to point to kundera maven repository as given below (under repositories section in your pom.xml):

```
 <repository>
    <id>sonatype-nexus</id>
    <name>Kundera Public Repository</name>
    <url>https://oss.sonatype.org/content/repositories/releases</url>
    <releases>
	<enabled>true</enabled>
    </releases>
    <snapshots>
	<enabled>false</enabled>
    </snapshots>
 </repository>
 <repository>
   <id>riptano</id>
   <name>riptano</name>
   <url>http://mvn.riptano.com/content/repositories/public</url>
</repository>
```

### Dependency Section

Add dependency for Kundera (as given below) under dependencies section. (Include dependency related to datastore you are using. kundera-core is required in all cases.)
```
 <dependency>
   <groupId>com.impetus.core</groupId>
   <artifactId>kundera-core</artifactId>
   <version>2.3</version>
 </dependency>
 <dependency>
   <groupId>com.impetus.client</groupId>
   <artifactId>kundera-cassandra</artifactId>
   <version>2.3</version>
 </dependency>
 <dependency>
   <groupId>com.impetus.client</groupId>
   <artifactId>kundera-hbase</artifactId>
   <version>2.3</version>
 </dependency>
 <dependency>
   <groupId>com.impetus.client</groupId>
   <artifactId>kundera-mongo</artifactId>
   <version>2.3</version>
 </dependency>
 <dependency>
   <groupId>com.impetus.client</groupId>
   <artifactId>kundera-rdbms</artifactId>
   <version>2.3</version>
 </dependency>
 <dependency>
   <groupId>com.impetus.kundera.rest</groupId>
   <artifactId>kundera-rest</artifactId>
   <version>2.3</version>
 </dependency>
 <dependency>
   <groupId>com.impetus.client</groupId>
   <artifactId>kundera-redis</artifactId>
   <version>2.3</version>
 </dependency>

```

## 3. Build From Source

Kundera is maven based project and it contains following modules:

* Kundera-core
* Kundera-cassandra
* Kundera-hbase
* Kundera-mongo
* Kundera-rest
* Kundera-tests
* Kundera-redis

### Setup Git

```
git config --global user.name "Your user name"
git config --global user.email "You email ID registered with Github"
```
### Checkout and build

```
git init
git remote add origin git@github.com:<your github user ID>/Kundera.git
git clone git@github.com:impetus-opensource/Kundera.git
(OR using https: git clone https://github.com/impetus-opensource/Kundera)
cd Kundera
git checkout trunk (Change "trunk" to other branch,in case want to build any tag version)
mvn clean install/mvn clean install -Dmaven.test.skip=true (For skipping test cases because they will fail if server is not running)
mvn eclipse:clean eclipse:eclipse (generate eclipse project)
```

### Building Specific Module

To build a specific module, you need to execute mvn clean install -P{moduleName}. Available profiles are:

* cassandra
* hbase
* mongo
* rdbms
* redis

For example to build hbase, you need to execute:

```
mvn clean install -Phbase
```


***

[<<< Back to Releases](https://github.com/impetus-opensource/Kundera/wiki/Releases)

[[Home]]