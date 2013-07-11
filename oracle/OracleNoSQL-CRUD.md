Insert, Find, Update and Remove operations are pure-JPA and are straightforward.

```
        Person person = new Person();
        person.setPersonId("1");
        person.setPersonName("John Smith");
        person.setAge(32);
        
        EntityManagerFactory emf = Persistence.createEntityManagerFactory("oracle_nosql_pu");
        EntityManager em = emf.createEntityManager();
        
        //Insert data
        em.persist(person);
        
        em.clear();   //Clear cache before finding record
        
        //Search for data
        Person peronFound = em.find(Person.class, "1");        
        
        //Update data
        person.setAge(33);
        em.merge(person);
        
        //Delete data
        em.remove(person);
        
        em.close();
        emf.close();
```


<table border="0">
<tr>
<td width="300" align="left"><a href="https://github.com/impetus-opensource/Kundera/wiki/Oracle-NoSQL-Configuration">Previous</a></td>
<td width="400" align="center"><a href="https://github.com/impetus-opensource/Kundera/wiki/Kundera-OracleNoSQL">Home</a></td>
<td width="300" align="right"><a href="https://github.com/impetus-opensource/Kundera/wiki/Oracle-NoSQL-Storage-of-Embedded-Objects">Next</a></td>
</tr>
</table>
