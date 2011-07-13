In order to demonstrate Kundera's power, we'll make a twitter like application for persisting users and their tweets in our favorite data-stores.
(Code for this example can be found at separate project: http://github.com/impetus-opensource/Kundera-Examples)

# Entities
## User
    import javax.persistence.CascadeType;
    import javax.persistence.Embedded;
    import javax.persistence.Entity;
    import javax.persistence.FetchType;
    import javax.persistence.Id;
    import javax.persistence.OneToMany;
    import javax.persistence.OneToOne;
    import javax.persistence.Table;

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

        //Constructors, getters and setters omitted
    }

## PersonalDetail
    import javax.persistence.Embeddable;

    @Embeddable
    public class PersonalDetail
    {
        private String personalDetailId;
        private String name;
        private String password;
        private String relationshipStatus;
        //Constructors, getters and setters omitted
    }
## Tweet
    import javax.persistence.Embeddable;
    @Embeddable
    public class Tweet
    {
        private String tweetId;
        private String body;
        private String device;
        //Constructors, getters and setters omitted
    }
## Preference
    import javax.persistence.Column;
    import javax.persistence.Entity;
    import javax.persistence.Id;
    import javax.persistence.Table;
    @Entity
    @Table(name = "preference", schema = "Kundera-Examples")
    public class Preference
    {
        @Id
        String preferenceId;

        @Column(name = "website_theme")
        String websiteTheme;

        @Column(name = "privacy_level")
        String privacyLevel; // 1, 2, 3

        //Constructors, getters and setters omitted
    }

## ExternalLink
    import javax.persistence.Column;
    import javax.persistence.Entity;
    import javax.persistence.Id;
    import javax.persistence.Table;

    @Entity
    @Table(name = "externalLinks", schema = "Kundera-Examples")
    public class ExternalLink
    {
        @Id
        private String extLinkId;

        @Column(name = "link_type")
        private String linkType;

        @Column(name = "link_address")
        private String linkAddress;

        //Constructors, getters and setters omitted
    }
