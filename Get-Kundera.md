# **Build steps**
kundera uses maven as build tool, so build process is not at all difficult.

You can either build Kundera from source code or directly download Kundera jar from github.

## Build From Source
### 1.Setup Git
git config --global user.name "Your name"

git config --global user.email <You email ID registered with Github>

### 2. Checkout and build
git remote add origin git@github.com:<your github user ID>/Kundera.git

git clone git@github.com:impetus-opensource/Kundera.git

cd Kundera

git checkout Kundera-2.0.1

mvn clean install

mvn eclipse:clean eclipse:eclipse

## Download Jar
You can download latest Kundera jar from here:
https://github.com/downloads/impetus-opensource/Kundera/kundera-2.0.1.jar
___
Some important FAQ about the build-

* The unit tests use embedded cassandra server instance at port 9165
* The unit tests use their own storage-config.xml file in test/resources folder
* The unit tests can be run on Externally running Cassandra server. However, do copy test's keyspace to storage-config.xml file and change the tests' setup method to comment out embedded mode and also correct the port to point to External cassandra server.
* The pom.xml file contains system dependency link to 5 jar files copied in trunk/lib folder from Cassandra lib folder. The current trunk code supports cassandra version 0.6.1. Change/replace the jar files from your Cassandra installation in case of other versions and correct the entries in pom.xml file. The jar files are-
  * apache-cassandra-0.6.1.jar
  * clhm-production.jar
  * high-scale-lib.jar
  * libthrift.jar
  * pelops.jar
  * mongo-2.5.3.jar


[[Home]]