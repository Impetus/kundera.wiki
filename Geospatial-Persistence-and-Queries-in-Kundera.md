Kundera allows you to store and query on geographical data in NoSQL. (Currently only MongoDB is supported). 

Different databases may have different ways and formats of storing geographical information. Kundera abstracts over this and provides a standard and cross-database interface for geographical database persistence and queries.

Since JPA doesn't include any GIS related specification, Kundera uses [Simple Features Specification](http://www.opengeospatial.org/standards/sfa) from [Open Geospatial Consortium (OGC)](http://www.opengeospatial.org) which is the most popular industry standard for providing inter operable solutions that "geo-enable" the Web, wireless and location-based services and mainstream IT.

Kundera uses [JTS Topology Suite](http://www.vividsolutions.com/jts/JTSHome.htm), which conforms to the Simple Features Specification for SQL published by the Open GIS Consortium.

In this document, we are going to explain how to declare geolocation fields, specify geospatial indexes, perform CRUD and run Geospatial queries. MongoDB will be used as datastore.

## Declaring Geolocation Field

All geolocation fields should have data-type com.impetus.kundera.gis.geometry.Point which has following signature:

```
public class Point extends com.vividsolutions.jts.geom.Point 
{     
}
```

Point class encapsulates x, y and z coordinates. (z is unused as only 2D indexes are supported). Geolocation fields are allowed in entity classes as well as Embeddable classes.
An entity class called Person and embedded class Vehicle are shown below. 

### Person.java
```
import javax.persistence.Column;
import javax.persistence.Embedded;
import javax.persistence.Entity;
import javax.persistence.Id;
import javax.persistence.Table;

import com.impetus.kundera.gis.geometry.Point;
import com.impetus.kundera.index.Index;
import com.impetus.kundera.index.IndexCollection;

@Entity
@Table(name="PERSON_LOCATION", schema = "KunderaExamples@mongoTest")
@IndexCollection(columns = { @Index(name = "currentLocation", type = "GEO2D")})
public class Person
{
    @Id
    @Column(name = "PERSON_ID")
    private int personId;    
    
    @Column(name = "PERSON_NAME")
    private String name;
  
    @Column(name = "CURRENT_LOCATION")
    private Point currentLocation;

    @Embedded
    private Vehicle vehicle;
    
    //Constructors and getters/ setters go here
}

```

### Vehicle.java

```
import javax.persistence.Column;
import javax.persistence.Embeddable;

import com.impetus.kundera.gis.geometry.Point;
import com.impetus.kundera.index.Index;
import com.impetus.kundera.index.IndexCollection;

@Embeddable
@IndexCollection(columns = { @Index(name = "currentLocation", type = "GEO2D"),
        @Index(name = "previousLocation", type = "GEO2D") })
public class Vehicle
{
    @Column(name = "CURRENT_VEHICLE_LOCATION")
    private Point currentLocation;

    @Column(name = "PREVIOUS_VEHICLE_LOCATION")
    private Point previousLocation;
    
    //Constructors and getters/ setters go here
}
```