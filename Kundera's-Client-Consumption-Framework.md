# Introduction

Purpose of Kundera's Client Consumption Framework is to enable Kundera powered applications to provide new ways for other clients to interact with it. A common use case is a reporting solution on NoSQL datastore that is not part of core-application but is hosted elsewhere. This framework provides a layer that other client applications can interact to. Those client applications can leverage Kundera's power and simplicity, not to forget business logic that's already been written as part of core application.

# Kundera-REST Interface

Currently Kundera support REST based interface (Kundera-REST) for what we'll call as "Client consumer applications". Why we choose REST? Umm...because REST has emerged over the past few years as a predominant Web service design model. REST has increasingly displaced other design models such as SOAP and WSDL due to its simpler style. Simplicity runs in parallel with Kundera, ain't it?

Before we explain further, see image below to understand how it works:

![Kundera's Client Consumption Framework](https://docs.google.com/uc?id=0Bw5c4oycbYfdQ3ZTU0hGRFBPN28)

# How to use

## Configuration
Kundera uses Jersey implementation of JAX-RS for implementing REST resources. You would need to put an entry of JAX-RS Servlet into web.xml file in your web application that uses Kundera.

```
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns="http://java.sun.com/xml/ns/javaee" xmlns:web="http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
	xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
	id="WebApp_ID" version="2.5">	
	<servlet>		
		<servlet-name>JAX-RS Servlet</servlet-name>		
		<servlet-class>com.sun.jersey.spi.container.servlet.ServletContainer</servlet-class>
		<init-param>
			<param-name>com.sun.jersey.config.property.packages</param-name>
			<param-value>com.impetus.kundera.rest.resources</param-value>
		</init-param>
		<init-param>
			<param-name>com.sun.jersey.config.feature.Redirect</param-name>
			<param-value>true</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
	</servlet>
	<servlet-mapping>
		<servlet-name>JAX-RS Servlet</servlet-name>
		<url-pattern>/rest/*</url-pattern>
	</servlet-mapping>
</web-app>
```

## REST URLs supported

Operations supported in Kundera are explained below:

We'll use these acronyms:
```
<host> : Host URL where Kundera powered web application is hosted.
<port> : Port on while web application listens.
<web-context-url> : Web context URL.
<JAX-RS Servlet URL Path> : URL path of JAX-RS servlet. In the above web.xml file, its value is /rest.
```

### Get Application Token

While starting your REST client application, you would need to get Application token. Your client application would typically store it into session or a variable that is available throughout application uptime.

**URL:**
```
http://<host>:<port>/<web-context-url>/<JAX-RS Servlet URL Path>/kundera/api/application/<persistence units>
```

**Corresponding JPA operation:**
```
Persistence.createEntityManagerFactory(persistenceUnits);
```
 
**HTTP Method:** GET

**Headers to be set:** None

**Output:** Response status of OK, with Application token as String value.

### Get Schema Metadata

**URL:**
```
http://<host>:<port>/<web-context-url>/<JAX-RS Servlet URL Path>/kundera/api/metadata/schemaList/<persistence units>
```

**Corresponding JPA operation:**
```
entityManagerFactory.getMetaModel();
```

**HTTP Method:** GET

**Headers to be set:** None

**Output:** Response status of OK, with schema info as per below format:

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<schemaMetadata>
	<schemaList>
		<schemaName>KunderaExamples</schemaName>
		<tables>
			<entityClassName>Book</entityClassName>
			<tableName>BOOK</tableName>
		</tables>
	</schemaList>
</schemaMetadata>
```

### Get Session Token

For performing a (group of) CRUD operation, you would need to get session token. It will exist as long as you don't close session. Your client application would typically store it into a local variable and discard it after closing session.

**URL:**
```
http://<host>:<port>/<web-context-url>/<JAX-RS Servlet URL Path>/kundera/api/session
```

**Corresponding JPA operation:**
```
entityManagerFactory.createEntityManager();
```

**HTTP Method:** GET

**Headers to be set:** 
```
Name: x-at
Value: <Application token>
```
**Output:** Response status of OK, with Session token as String value.

### Begin Transaction
After creating a session, you can group a set of CRUD operations a part of transaction. You begin a transaction using this interface.

**URL:**
```
http://<host>:<port>/<web-context-url>/<JAX-RS Servlet URL Path>/kundera/api/tx
```

**Corresponding JPA operation:**
```
entityManager.getTransaction().begin();
```

**HTTP Method:** GET

**Headers to be set:** 
```
Name: x-st
Value: <Session token>
```
**Output:** Response status of OK.

### Write Entity

### Find Entity by primary key

### Update Entity

### Delete Entity

### Select all records

### Run JPA Query

### Commit Transaction

You can commit a transaction using this interface.

**URL:**
```
http://<host>:<port>/<web-context-url>/<JAX-RS Servlet URL Path>/kundera/api/tx
```

**Corresponding JPA operation:**
```
entityManager.getTransaction().commit();
```

**HTTP Method:** POST

**Headers to be set:** 
```
Name: x-st
Value: <Session token>
```

### Rollback Transaction

You can rollback a transaction using this interface.

**URL:**
```
http://<host>:<port>/<web-context-url>/<JAX-RS Servlet URL Path>/kundera/api/tx
```

**Corresponding JPA operation:**
```
entityManager.getTransaction().rollback();
```

**HTTP Method:** DELETE

**Headers to be set:** 
```
Name: x-st
Value: <Session token>
```

### Flush session
You may choose to flush session as and when you need it.

**URL:**
```
http://<host>:<port>/<web-context-url>/<JAX-RS Servlet URL Path>/kundera/api/session
```

**Corresponding JPA operation:**
```
entityManager.flush();
```

**HTTP Method:** PUT

**Headers to be set:** 
```
Name: x-st
Value: <Session token>
```
**Output:** Response status of OK.

### Clear session
You may choose to clear session as and when you need it.

**URL:**
```
http://<host>:<port>/<web-context-url>/<JAX-RS Servlet URL Path>/kundera/api/session/clear
```

**Corresponding JPA operation:**
```
entityManager.clear();
```

**HTTP Method:** DELETE

**Headers to be set:** 
```
Name: x-st
Value: <Session token>
```
**Output:** Response status of OK.

### Close session

After you are done with a session, you can close it and discard session token variable.

**URL:**
```
http://<host>:<port>/<web-context-url>/<JAX-RS Servlet URL Path>/kundera/api/session
```

**Corresponding JPA operation:**
```
entityManager.close();
```

**HTTP Method:** DELETE

**Headers to be set:** 
```
Name: x-st
Value: <Session token>
```
**Output:** Response status of OK.

### Close Application
Typically while shutting down your REST client application, you would want to get rid of (or close gracifully) your connection to Kundera. This would invalid Application Token.

**URL:**
```
http://<host>:<port>/<web-context-url>/<JAX-RS Servlet URL Path>/kundera/api/application
```

**Corresponding JPA operation:**
```
entityManagerFactory.close();
```

**HTTP Method:** DELETE

**Headers to be set:** 
```
Name: x-at
Value: <Application token>
```

**Output:** Response status of OK.

