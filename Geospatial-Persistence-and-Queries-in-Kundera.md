Kundera allows you to store and query on geographical data in NoSQL. (Currently only MongoDB is supported). 

Different databases may have different ways and formats of storing geographical information. Kundera abstracts over this and provides a standard and cross-database interface for geographical database persistence and queries.

Since JPA doesn't include any GIS related specification, Kundera uses [Simple Features Specification](http://www.opengeospatial.org/standards/sfa) from [Open Geospatial Consortium (OGC)](http://www.opengeospatial.org) which is the most popular industry standard for providing inter operable solutions that "geo-enable" the Web, wireless and location-based services and mainstream IT.

Kundera uses [JTS Topology Suite](http://www.vividsolutions.com/jts/JTSHome.htm), which conforms to the Simple Features Specification for SQL published by the Open GIS Consortium.
