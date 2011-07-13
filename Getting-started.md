In order to demonstrate Kundera's power, we'll make a twitter like application for persisting users and their tweets in our favorite data-stores.
(Code for this example can be found at separate project: http://github.com/impetus-opensource/Kundera-Examples)

# Entities
## User
    @Entity
    @Table(name = "users", schema = "Kundera-Examples")
    public class User implements Serializable
    {
        @Id
        private String userId;

        // Embedded object, will persist co-located
        @Embedded
        private PersonalDetail personalDetail;

        // Embedded collection, will persist co-located
        @Embedded
        private List<Tweet> tweets;

        // One to many, will be persisted separately
        @OneToMany(cascade = { CascadeType.ALL }, fetch = FetchType.EAGER)
        private List<User> friends; // List of users whom I follow

        //One to many, will be persisted separately
        @OneToMany(cascade = { CascadeType.ALL }, fetch = FetchType.EAGER)
        private List<User> followers; // List of users who are following me

        // One-to-one, will be persisted separately
        @OneToOne(cascade = { CascadeType.ALL }, fetch = FetchType.EAGER)
        private Preference preference;

        // One to many, will be persisted separately
        @OneToMany(cascade = { CascadeType.ALL }, fetch = FetchType.EAGER)
        private Set<ExternalLink> externalLinks;

        //Constructor, getters, setters go here    
    }

## PersonalDetail

## Tweet

## Preference

## ExternalLink
