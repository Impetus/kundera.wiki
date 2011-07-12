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
* The unit tests can be run on Externally running Cassandra server. What you need to do is modify persistence.xml to provide a property like 
**<property name="server.config" value="$SERVER_PATH$/cassandra.yaml"/>**. Rest will be taken care by Kundera.


[[Home]]