## Release: 2.0.4

First round of Kundera (2.0.4) Performance testing was done for Cassandra only. Results for MongoDB and HBase would follow soon.

Kundera - Cassandra Performance
Kundera Performance was compared against Hector / Pelops. Why Hector / Pelops? Kundera is an object-to-datastore maping tool and Hector / Pelops are high level Cassandra clients and therefore this comparison can be argued against but the intent was to calculate the overhead that Kundera is adding while it provides the mapping and other real cool features. 

Kundera – Cassandra provides lucene based indexing and therefore has an additional work to do on top of what a normal Hector/Pelops persist call would do. Therefore the numbers below are in two subsections; With Indexing and Without Indexing.

*As Pelops and Hector does not provide indexing support. So we did an attempt to compare results b/w Pelops, Hector and Kundera without index support. Result are published on this [link](https://github.com/impetus-opensource/Kundera/wiki/Kundera-Performance:-No-indexing)

