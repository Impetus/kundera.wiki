Kundera allows you to specify data-store specific hooks into a configuration file. You need to add below property into persistence.xml for your persistence unit. Here kundera-mongo.properties is the name of configuration file that must be in classpath of your application:

```
<property name="kundera.client.property" value="kundera-mongo.properties" />
```
You specify properties in this file as key-value pairs.

## Servers List

```
mongodb.servers=192.168.145.67:27017,192.168.145.118:27017,192.168.145.54:27017
```

## Read Preference

```
read.preference=primary
```

## Socket Timeout

```
socket.timeout=10000
```