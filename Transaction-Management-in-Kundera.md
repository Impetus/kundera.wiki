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

EntityManagerImpl class in Kundera implements both javax.persistence.EntityManager and javax.persistence.EntityTransaction. This means they are available to you for use, just the way you use them in enterprise java application in relational world.

Here is an example:
```
EntityManagerFactory emf = Persistence.createEntityManagerFactory("cassandra_pu");
EntityManager em = emf.createEntityManager();
em.setFlushMode(FlushModeType.COMMIT);   //Necessary for flusing on transaction commit, AUTO option flushes automatically
em.getTransaction().begin();

Person p1 = new Person("1", "Amresh");
Person p2 = new Person("2", "Vivek");
Person p3 = new Person("3", "Kuldeep");

em.persist(p1);
em.persist(p2);
em.persist(p3);

em.getTransaction().commit();  //Will write p1, p2, p3 to database

Person pp1 = em.find(Person.class, "1");    //Not null
Person pp2 = em.find(Person.class, "2");    //Not null
Person pp3 = em.find(Person.class, "3");    //Not null

p2.setPersonName("Junk value");
em.merge(p2);
em.getTransaction().rollback();
pp2 = em.find(Person.class, "2");    //Not null, and person name still "Vivek"
```

Refer to test case [EntityTransactionTest](https://github.com/impetus-opensource/Kundera/blob/trunk/kundera-cassandra/src/test/java/com/impetus/client/crud/EntityTransactionTest.java) for more on this.

## Java Transaction API (JTA)






 