In order to demonstrate Kundera's power, we'll make a twitter like application for persisting users and their tweets in our favorite data-stores.
(Code for this example can be found at separate project: http://github.com/impetus-opensource/Kundera-Examples)

# Data Model
  Beauty of Kundera is that it persists same entity class differently as required by underline persistence store. So, in our example the same entity (with same set of annotations) will be used to persist in different data-models supported by column family (Cassandra/ HBase) or document data-store(MongoDB). Shown below are the Cassanda, HBase and MongoDB data models used in the example.

## Cassandra Data Model

![Cassandra Data Model](https://docs.google.com/uc?id=0B7bEs21Ugk11NWFlMDViNjItYmUyNi00MGRhLWEwNmEtZjA5M2U0NGYzMDcx&hl=en_US)
## HBase Data Model

![HBase Data Model](https://docs.google.com/uc?id=0B7bEs21Ugk11YTQwNmZmN2YtMzlkZC00ZGU4LWExNzktMDY5ODllMjMwMzhk&hl=en_US)
## MongoDB Data Model

![MongoDB Data Model](https://docs.google.com/uc?id=0B7bEs21Ugk11ZTMwZGI3N2YtZGU0ZS00MDY2LThiMGYtYmI3ZWEwODUwYTMz&hl=en_US)

# Entities
In this example, we'll use below entities:

1. User - Top level entity for users of twitter like application
2. Preference - User's website preference
3. ExternalLink(s) - Web links added by user.

Apart from these, we'll use these embedded objects (POJOs) within User entity. 

1. Personal Detail - User's personal details.
2. Tweet(s) - List of messages tweeted by user.

Embedded objects are persisted co-located with underlying entity by Kundera (just like relational databases wherein JPA specifies that attributes of Embedded objects are persisted as column in the entity it is embedded)
Entities added as relationships are persisted as separate column family/ document. Kundera maintains this relationship internally by adding additional column in parent entity for each relationship. 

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

        // Element collection, will persist co-located
        @ElementCollection
        @CollectionTable(name = "tweeted")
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


# Configuration
persistence.xml is the only file where you are required to put all your settings. It should be put into META-INF folder under your classpath. In this example, we have put 3 persistence units named - twissandra, twibase and twingo for Cassandra, Hbase and MongoDB respectively. In our code example(to be explained next), you can use one of these persistence units and store/ retrieve your entities into your data-store interchangeably.

	<persistence xmlns="http://java.sun.com/xml/ns/persistence" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		xsi:schemaLocation="http://java.sun.com/xml/ns/persistence
		http://java.sun.com/xml/ns/persistence/persistence_1_0.xsd"
		version="1.0">
		<persistence-unit name="twissandra">
			<provider>com.impetus.kundera.ejb.KunderaPersistence</provider>		
			<properties>
				<property name="server.config" value="/usr/local/cassandra/conf/cassandra.yaml"/>
				<property name="kundera.nodes" value="localhost"/>
				<property name="kundera.port" value="9165"/>
				<property name="kundera.keyspace" value="Kundera-Examples"/>
				<property name="kundera.dialect" value="cassandra"/>
				<property name="kundera.client" value="Pelops"/>
				<property name="kundera.cache.provider_class" value="com.impetus.kundera.cache.ehcache.EhCacheProvider"/>
	            <property name="net.sf.ehcache.configurationResourceName" value="/ehcache-test.xml"/>  			
			</properties>		
		</persistence-unit>
		<persistence-unit name="twibase">
			<provider>com.impetus.kundera.ejb.KunderaPersistence</provider>		
			<properties>
				<property name="kundera.nodes" value="localhost"/>
				<property name="kundera.port" value="9165"/>
				<property name="kundera.keyspace" value="Kundera-Examples"/>
				<property name="kundera.dialect" value="hbase"/>
				<property name="kundera.client" value="Hbase"/>
				<property name="kundera.cache.provider_class" value="com.impetus.kundera.cache.ehcache.EhCacheProvider"/>
	            <property name="net.sf.ehcache.configurationResourceName" value="/ehcache-test.xml"/>		
				
			</properties>
		</persistence-unit>
	        <persistence-unit name="twingo">
			<provider>com.impetus.kundera.ejb.KunderaPersistence</provider>		
			<properties>
				<property name="kundera.nodes" value="localhost"/>
				<property name="kundera.port" value="27017"/>
				<property name="kundera.keyspace" value="Kundera-Examples"/>
				<property name="kundera.dialect" value="mongodb"/>
				<property name="kundera.client" value="MongoDB"/>
			</properties>
		</persistence-unit>	
	</persistence>

# Twitter Service
This service provides methods for reading and writing user details and their tweets.

	import javax.persistence.EntityManager;
	import javax.persistence.Query;
	
	//Other imports omitted	
	public class TwitterService
	{
	    private EntityManager em;
	    public TwitterService2(String persistenceUnitName)
	    {
	        if (em == null)
	        {
	            try
	            {
	                em = getEntityManager(persistenceUnitName);
	            }
	            catch (Exception e)
	            {
	                e.printStackTrace();
	            }
	        }
	    }
	    
	    private EntityManager getEntityManager(String persistenceUnitName)
	    {
	        Configuration conf = new Configuration();
	        return conf.getEntityManager(persistenceUnitName);
	    }
	
	    public void close()
	    {
	        if (em != null)
	        {
	            em.close();
	        }
	    }	
	    
	    public void addUser(String userId, String name, String password, String relationshipStatus)
	    {
	        User user = new User(userId, name, password, relationshipStatus);
	        em.persist(user);
	    }	
	    
	    public void savePreference(String userId, Preference preference)
	    {
	        User user = em.find(User.class, userId);
	        user.setPreference(preference);
	        em.persist(user);
	    }	
	    
	    public void addExternalLink(String userId, String linkType, String linkAddress)
	    {
	        User user = em.find(User.class, userId);
	        user.addExternalLink(new ExternalLink(linkType, linkAddress));
	
	        em.persist(user);
	    }	
	    
	    public void addTweet(String userId, String tweetBody, String device)
	    {
	        User user = em.find(User.class, userId);
	        user.addTweet(new Tweet(tweetBody, device));
	        em.persist(user);
	    }	
	    
	    public void startFollowing(String userId, String friendUserId)
	    {
	        User user = em.find(User.class, userId);
	        User friend = em.find(User.class, friendUserId);
	
	        user.addFriend(friend);
	        em.persist(user);
	
	        friend.addFollower(user);
	        em.persist(friend);
	    }	
	    
	    public void addFollower(String userId, String followerUserId)
	    {
	        User user = em.find(User.class, userId);
	        User follower = em.find(User.class, followerUserId);
	
	        user.addFollower(follower);
	        em.persist(user);
	    }	
	    
	    public List<Tweet> getAllTweets(String userId)
	    {
	        Query q = em.createQuery("select u from User u where u.userId =:userId");
	        q.setParameter("userId", userId);
	        List<User> users = q.getResultList();
	        if (users == null || users.isEmpty())
	        {
	            return null;
	        }
	        else
	        {
	            return users.get(0).getTweets();
	        }
	    }	
	    
	    public List<User> getFollowers(String userId)
	    {
	        Query q = em.createQuery("select u from User u where u.userId =:userId");
	        q.setParameter("userId", userId);
	        List<User> users = q.getResultList();
	        if (users == null || users.isEmpty())
	        {
	            return null;
	        }
	        return users.get(0).getFollowers(); 
	    }	
	    
	    public List<Tweet> findTweetByBody(String tweetBody)
	    {
	        Query q = em.createQuery("select u.body from User u where u.body like :body");
	        q.setParameter("body", tweetBody);
	        List<Tweet> tweets = q.getResultList();
	        return tweets;
	    }	
	    
	    public List<Tweet> findTweetByDevice(String deviceName)
	    {
	        Query q = em.createQuery("select u.device from User u where u.device like :device");
	        q.setParameter("device", deviceName);
	        List<Tweet> tweets = q.getResultList();
	        return tweets;
	    }
	}

# And finally...using Twitter Service
	//Imports here
	public class TwitterExample
	{    
	    public static void main(String[] args)
	    {
	        TwitterService service = new TwitterService("twissandra");
	        
	        //Add two users
	        service.addUser("0001", "Amresh", "password1", "married");
	        service.addUser("0002", "Saurabh", "password2", "single");
	        
	        //Save their preference
	        service.savePreference("0001", new Preference("Motif", "2"));
	        service.savePreference("0002", new Preference("High Contrast", "3"));
	        
	        //Add some external links 
	        service.addExternalLink("0001", "Facebook", "http://facebook.com/coolnerd");
	        service.addExternalLink("0001", "LinkedIn", "http://linkedin.com/in/devilmate");
	        
	        service.addExternalLink("0002", "GooglePlus", "http://plus.google.com/inviteme");
	        service.addExternalLink("0002", "Yahoo", "http://yahoo.com/profiles/itsmeamry");   
	        
	        //Add two tweets for each
	        service.addTweet("0001", "Here is my first tweet", "Web");
	        service.addTweet("0001", "Here is my second tweet", "Mobile");
	        
	        service.addTweet("0002", "And here is first one from me", "Phone");
	        service.addTweet("0002", "Another one from me", "text");
	        
	        //User 1 starts following user 2
	        service.startFollowing("0001", "0002");
	        
	        //Print all tweets from user 1
	        List<Tweet> tweetsUser1 = service.getAllTweets("0001");
	        System.out.println(tweetsUser1);
	        
	        //Search tweets by body
	        List<Tweet> user1Tweet = service.findTweetByBody("first tweet");
	        List<Tweet> user2Tweet = service.findTweetByBody("first one from me");        
	        System.out.println(user1Tweet);
	        System.out.println(user2Tweet);
	        
	        //Search tweets by device
	        List<Tweet> webTweets = service.findTweetByDevice("Web");
	        List<Tweet> mobileTweets = service.findTweetByDevice("Mobile");
	        System.out.println(webTweets);
	        System.out.println(mobileTweets);
	        
	    }
	}


[[Home]]


  