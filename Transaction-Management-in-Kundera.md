Transaction handling in NoSQL is challenging. Most of them don't provide a way to ensure atomicity and concurrency and it's programmer's responsibility to ensure those cases where things may go wrong. Things get complicated when more than one data-stores are involved (cross-datastore persistence).

Kundera, being a JPA provider supports Transaction Management. There are two ways you can achieve this. Keep reading.

## EntityTransaction Methods

javax.persistence.EntityTransaction interface provides following methods for defining transaction boundaries and managing transactions on operations. 

```
  public abstract void begin();
  public abstract void commit();
  public abstract void rollback();
  public abstract void setRollbackOnly();
  public abstract boolean getRollbackOnly();
  public abstract boolean isActive();
```

EntityManagerImpl class in Kundera implements both javax.persistence.EntityManager and javax.persistence.EntityTransaction. This means they are available to you for use, just the way you use in enterprise java application in relational world.

## Java Transaction API (JTA)






 