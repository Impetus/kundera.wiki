Kundera is maven based project and it contains following modules:
### **Modules**
* **Kundera-core**         _(Kundera core)_
* **Kundera-cassandra**    _(Kundera Cassandra clients)_
* **Kundera-hbase**        _(Kundera HBase client)_
* **Kundera-mongo**        _(Kundera MongoDB client)_
* **Kundera-rest**         _(Kundera Rest client)_
* **Kundera-tests**        _(Kundera Test)_

### **Git build process:**
* **``` git clone git://github.com/impetus-opensource/Kundera.git```**
* **``` git checkout trunk ``` (Change "trunk" to other branch,in case want to build any tag version).**
* **``` cd Kundera ```**
* To build complete project, please execute **``` mvn clean install ```**
* To build specific module, you need to execute **``` mvn clean install -P{moduleName}```**. Available profiles are: 
       * cassandra
       * hbase
       * mongo
       * rdbms

  For example to build hbase, you need to execute: **``` mvn clean install -Phbase ```**.

* **Skipping Tests:**

   You simply need to execute **``` mvn clean install -DskipTests ```**

[Home](https://github.com/impetus-opensource/Kundera/wiki)