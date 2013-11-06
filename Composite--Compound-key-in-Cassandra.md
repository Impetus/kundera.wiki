Cassandra provides support of [composite key](http://www.datastax.com/docs/1.1/ddl/column_family#composite-columns) via CQL3.0. To use Kundera with composite key support over Cassandra, we need to make sure order of fields defined in embeddable entity(e.g. CompoundKey) should be same as while creating column family script. For example:
```
CREATE TABLE users (
    user_id varchar,
    first_name varchar,
    last_name varchar,
    city varchar,
    PRIMARY KEY (user_id, first_name));
```
Here order is user_id, first_name. user_id can be termed as partition key and first_name is "cluster/remaining key".

So to ensure ordering, while defining embeddable entity within Kundera, it must be in same order. For example:
```
@Embeddable
public class CassandraCompoundKey
{
    @Column private String user_id,;             ====> {partition key}
    @Column private String first_name;           ====> {cluster/remaining key}

```

```
CREATE TABLE "CompositeUserAssociation" (
  "userId" text,
  "tweetId" int,
  "timeLineId" uuid,
  age int,
  first_name text,
  last_name text,
  "tweetBody" text,
  "tweetDate" timestamp,
  "userInfo_id" text,
  PRIMARY KEY ("userId", "tweetId", "timeLineId")
) ;

```
```
CREATE TABLE "UserInfo" (
  key text PRIMARY KEY,
  age int,
  first_name text,
  last_name text
) ;

CREATE INDEX UserInfo_age_idx ON "UserInfo" (age);

CREATE INDEX UserInfo_first_name_idx ON "UserInfo" (first_name);

CREATE INDEX UserInfo_last_name_idx ON "UserInfo" (last_name);
```