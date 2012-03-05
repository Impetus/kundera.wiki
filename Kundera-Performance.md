First round of Kundera (2.0.4) Performance testing was done for Cassandra only. Results for MongoDB and HBase would follow soon.

### Kundera - Cassandra Performance
Kundera Performance was compared against Hector / Pelops. Why Hector / Pelops? Kundera is an object-to-datastore maping tool and Hector / Pelops are high level Cassandra clients and therefore this comparison can be argued against but the intent was to calculate the overhead that Kundera is adding while it provides the mapping and other real cool features. 

Kundera – Cassandra provides lucene based indexing and therefore has an additional work to do on top of what a normal Hector/Pelops persist call would do. Therefore the testing was done for two scenarios; [Kundera Without Indexing Support] (https://github.com/impetus-opensource/Kundera/wiki/Kundera-Performance:-Without-Indexing) and [Kundera With Indexing Support] (https://github.com/impetus-opensource/Kundera/wiki/Kundera-performance:-With-Indexing). The former would make sense when you want to do the apple to apple comparison while the latter would make more sense when you want to analyze the performance of Kundera along with its inbuilt support of indexing.

## 2.0.5 
 * [kundera cassandra performance(2.0.5)](https://github.com/impetus-opensource/Kundera/wiki/Kundera-Cassandra-performance-2.0.5)
 * [Kundera-Mongo-performance](https://github.com/impetus-opensource/Kundera/wiki/Kundera-Mongo-performance)