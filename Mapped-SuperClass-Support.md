### Introduction:
Mapped super class is used to define state and mapping information that is common to multiple entity classes.It is a super class which does not have any separate table.It is never be a part of persistent relationship and can be concrete or an abstract class. Kundera, being a JPA provider supports Mapped super class. 

### Why Support it ?

In order to become a stronger JPA provider Kundera has also enabled support of Mapped Superclasses.

### Examples:

**Mapped SuperClass** :
An example of the case of Mapped superclass being used as concrete class.
```
@MappedSuperclass
@Table(name = "TRNX")
public class Transaction 
{

    @Id
    private String txId;
    
    @Column
    private String bankIdentifier;

    
    @Column
    private Date transactionDt;
```

Entities for use Concrete class :

```
@Entity
@Table(name = "TRNX_CREDIT")
public class CreditTransaction extends Transaction
{

    @Column
    private Integer amount;

    @Column
    @Enumerated(EnumType.STRING)
    private Status txStatus;
```
```
@Entity
public class DebitTransaction extends Transaction
{

    @Column
    private Integer amount;

    @Column
    @Enumerated(EnumType.STRING)
    private Status txStatus;
```

**Inheritance Strategy**:
It can be implemnted in two ways :
 - Discriminator column :
 - Attribute Override
```
@Entity
@Table(name = "TRNX")
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "tx_type")
public class Transaction extends AbstractTransaction
{
    
    @Column
    private String bankIdentifier;
```

No join table support enabled

**Benefits **:
This will enable usage 
