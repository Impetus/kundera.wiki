Support for Embeddable objects has been added to Kundera-Kudu from 3.8 release. Embeddable columns are stored parallel to columns in primary table.

### EmbeddablePerson.java

```
@Entity
@Table(name = "PERSON_EMBED_KUDU", schema = "kudutest@kudu")
public class EmbeddablePerson
{
    @Id
    private String personId;

    private String personName;
    
    @Embedded
    private Address address;

}
```

### Address.java

```
@Embeddable
public class Address
{
    private String street;

    private String city;

    private String country;
}
```

The above embeddable `Address` is stored in `Table: PERSON_EMBED_KUDU` as follows:

Columns:
```
personId : String (Primary Key)
personName: String
street: String
city: String
country: String
```