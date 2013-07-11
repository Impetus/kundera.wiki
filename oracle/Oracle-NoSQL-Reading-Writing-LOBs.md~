OracleNoSQL supports reading/ writing of Large Objects [LOBs](http://docs.oracle.com/cd/NOSQL/html/GettingStartedGuide/lob.html) such as audio and video files. Using Kundera, you can read/ write LOBs using attribute of type [java.io.File](http://docs.oracle.com/javase/6/docs/api/java/io/File.html) in entity classes.

Here is an example:

### UserProfile.java

```
@Entity
@Table(name = "USER_PROFILE", schema = "HR_Store@oracle_nosql_pu")
public class UserProfile
{
    @Id
    @Column(name = "USER_ID")
    private int userId;

    @Column(name = "USER_NAME")
    private String userName;

    @Column(name = "PROFILE_PICTURE")
    private File profilePicture;
    
    public UserProfile(int userId, String userName, File profilePicture)
    {
        super();
        this.userId = userId;
        this.userName = userName;
        this.profilePicture = profilePicture;
    }

    //Getters and setters
}
```

LOBExample.java (Snippet)

```        
        //Insert user profile alongwith picture
        File file = new File("/home/amresh/MyPhoto.jpg");
        long fileSize = file.getTotalSpace();
        UserProfile userProfile = new UserProfile(1, "Amresh", file);
        em.persist(userProfile);

        //Clear Cache
        em.clear();

        //Find user profile
        UserProfile up = (UserProfile) em.find(UserProfile.class, 1);
        File myPicture = up.getProfilePicture();

        //Delete Profile
        em.remove(userProfile);
```

**Note:** Before performing LOB operations, you can configure below parameters that are applied on all operations until em.close() is called. (In absence, default OracleNoSQL settings are applied).

```
        em.setProperty("write.timeout", 10);
        em.setProperty("durability", Durability.COMMIT_WRITE_NO_SYNC);
        em.setProperty("time.unit", TimeUnit.SECONDS);
        em.setProperty("consistency", Consistency.NONE_REQUIRED);
```


<table border="0">
<tr>
<td width="300" align="left"><a href="https://github.com/impetus-opensource/Kundera/wiki/OracleNoSQL-JPA-Queries">Previous</a></td>
<td width="400" align="center"><a href="https://github.com/impetus-opensource/Kundera/wiki/Kundera-OracleNoSQL">Home</a></td>
<td width="300" align="right"><a href="https://github.com/impetus-opensource/Kundera/wiki/Oracle-NoSQL-Wishlist">Next</a></td>
</tr>
</table>
