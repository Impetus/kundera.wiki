Kundera + MongoDB [works like magic](http://xamry.wordpress.com/2011/05/02/working-with-mongodb-using-kundera/). Kundera allows you to specify MongoDB specific hooks into a configuration file that helps you use MongoDB's full power. You need to add below property into persistence.xml for your persistence unit. Here kundera-mongo.properties is the name of configuration file that must be in classpath of your application:

```
<property name="kundera.client.property" value="kundera-mongo.properties" />
```
You specify properties in this file as key-value pairs.

## Servers List

You would normally define server to connect to in "kundera.nodes" property under persistence.xml. However, if you have MongoDB servers running on multiple nodes and possibly different ports, This property comes to your rescue. Just specify this in kundera-mongo.properties, it will override the one given in persistence.xml.
```
mongodb.servers=192.168.145.67:27017,192.168.145.118:27017,192.168.145.54:27017
```

## Read Preference

MongoDB lets you choose whether you want to read data from primary or secondary server. You can specify this behaviour in the following way. Possible values are "primary" and "secondary".

```
read.preference=primary
```

## Socket Timeout

You can configure socket timeout (in millisecond) for time period, kundera will wait for connection to MongoDB before timing out.

```
socket.timeout=10000
```

A sample property file is available [here](https://github.com/impetus-opensource/Kundera/blob/trunk/kundera-mongo/src/test/resources/kundera-mongo.properties).


[<<< Back to Datastore Specific Configuration](https://github.com/impetus-opensource/Kundera/wiki/Data-store-Specific-Configuration)

[[Home]]