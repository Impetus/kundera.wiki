This page provides information on Kundera's performance while performing read/ write operations on different databases supported by it.

## Methodology Used

Kundera's performance was benchmarked against different native libraries it is based upon. Yahoo!'s [YCSB Framework](68.180.206.246/files/ycsb.pdf‎) was used for measuring throughput and latency. 

**Hardware used:**

* Processor: MD Athlon(tm) 64 X2 Dual Core Processor 4000+
* OS: CentOS 6.3
* RAM: 4GB

Source code is available at: https://github.com/impetus-opensource/kundera-benchmarks

Below sections summarize performance run results for different databases:

### Cassandra

**Workload:** 1 million

**No of threads:** 30

**Note:** _Kundera uses connection pool which gives slight benefit over raw thrift APIs with multiple threads (see Image 1)._

![Cassandra Performance Comparison](https://docs.google.com/uc?id=0Bw5c4oycbYfdZTlVTWlqYTF6M00)

  <center>_(Image 1: Cassandra Performance Comparison)_</center>

### HBase

**Workload:** 1 million

**No of threads:** 30

![HBase Performance Comparison](https://docs.google.com/uc?id=0Bw5c4oycbYfdNHRlX3RBdnZITUU)

  <center>_(Image 2: HBase Performance Comparison)_</center>

### MongoDB

**Workload:** 1 million

**No of threads:** 5

![MongoDB Performance Comparison](https://docs.google.com/uc?id=0Bw5c4oycbYfdaWFRTHpvWUtDVEE)


  <center>_(Image 3: MongoDB Performance Comparison)_</center>

### Neo4j

**Workload:** 1 million

**No of threads:** 20

![Neo4j Performance Comparison](https://docs.google.com/uc?id=0Bw5c4oycbYfdNXlWRDR6cGt5dlE)


  <center>_(Image 4: Neo4j Performance Comparison)_</center>

### Redis

**Workload:** 1 million

**No of threads:** 5 

![Redis Performance Comparison](https://docs.google.com/uc?id=0Bw5c4oycbYfdd2YtUDhpTmJUYkk)

  <center>_(Image 5: Redis Performance Comparison)_</center>

## Observations

Kundera puts a slight overhead against native libraries it uses. A quick glance at charts shown above would reveal that Kundera adds more latency to operations, and results in lower throughput as compared to its native library counterpart. These overheads are small and a good tradeoff if we look at kind of key services it provides, namely: Ease of use, persistence cache management, transaction handling, secondary indexes, polyglot persistence among others.


[[Home]]