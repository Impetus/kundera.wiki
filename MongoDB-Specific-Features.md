## Servers List

You would normally define servers to connect to in "kundera.nodes" property under persistence.xml. However, if you have MongoDB servers running on multiple nodes and possibly different ports, This property comes to your rescue. 
Just specify this in kundera-mongo.properties, it will override the one given in persistence.xml.

```
mongodb.servers=192.168.145.67:27017,192.168.145.118:27017,192.168.145.54:27017
```

OR, recommended way is XML configuration file (See XML at bottom)


## Read Preference

MongoDB lets you choose whether you want to read data from primary or secondary server. You can specify this behaviour in the following way into kundera-mongo.properties. Possible values are "primary" and "secondary".

```
read.preference=primary
```

OR, recommended way is XML configuration file (See XML at bottom)

## Socket Timeout

You can configure socket timeout (in millisecond) for time period, kundera will wait for connection to MongoDB before timing out.

```
socket.timeout=10000
```

OR, recommended way is XML configuration file (See XML at bottom)

A sample property file is available [here](https://github.com/impetus-opensource/Kundera/blob/trunk/kundera-mongo/src/test/resources/kundera-mongo.properties).

A sample XML configuration file is given below:

```
<?xml version="1.0" encoding="UTF-8"?>
<clientProperties>
    <datastores>
        <dataStore>
	    <name>mongo</name>
	    <connection>
	        <properties>
	            <property name="read.preference" value="primary"></property>
		    <property name="socket.timeout" value="100000"></property>
	        </properties>
	        <servers>
	            <server>
		        <host>192.168.145.168</host>
		        <port>27017</port>
		    </server>
	            <server>
		        <host>192.168.145.167</host>
		        <port>27018</port>
		    </server>
	        </servers>
	    </connection>
        </dataStore>
    </datastores>
</clientProperties>
```

[<<< Back to Datastore Specific Configuration](https://github.com/impetus-opensource/Kundera/wiki/Data-store-Specific-Configuration)

[[Home]]