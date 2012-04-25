## Introduction
In Kundera, we have taken inspiration from Hibernate to develop auto schema generation.
Like hibernate, Kundera also has four option for auto schema generation. They are: create, create-drop, update and validate.

## Scope
Best use of kundera auto schema is in test cases, because before running test cases, we would usually want schema to be created automatically before test cases are run. You can use this property in development also.

## Options
You need not worry about how to generate column family and tables in cassandra and hbase like noSql data stores, just use kundera and put a property named "kundera_ddl_auto_prepare" under <property></property> tag inside your persistence unit. 

Possible options are:
```
<property name="kundera_ddl_auto_prepare" value="create" />
```
It will first drop table if exist, then  create table.

```
<property name="kundera_ddl_auto_prepare" value="create-drop" />
```

First it will drop table if exist, then  create table and at last if you close emf ,then it will drop the created table.

```
<property name="kundera_ddl_auto_prepare" value="update" />
```

It will update table if exist, else it would create table.

```
<property name="kundera_ddl_auto_prepare" value="validate" />
```

It validates your entity to existing table,  if not matched, throws error.

**Note:** If you want to generate secondary indexes on entity columns, you have to specify this using annotation 
@Index at entity class with attribute (index = true ,columns = {name of columns})


[[Home]]