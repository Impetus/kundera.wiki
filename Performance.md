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

_Kundera uses thrift connection pool which gives slight benefit over raw thrift APIs with multiple threads(see image 1)._

![Cassandra Performance Comparison](https://docs.google.com/uc?id=0Bw5c4oycbYfdZTlVTWlqYTF6M00)


### HBase

**Workload:** 1 million

**No of threads:** 30

![HBase Performance Comparison](https://docs.google.com/uc?id=0Bw5c4oycbYfdNHRlX3RBdnZITUU)


### MongoDB

**Workload:** 1 million

**No of threads:** 5

![MongoDB Performance Comparison](https://docs.google.com/uc?id=0Bw5c4oycbYfdaWFRTHpvWUtDVEE)


### Neo4j

**Workload:** 1 million

**No of threads:** 20

![Neo4j Performance Comparison](https://docs.google.com/uc?id=0Bw5c4oycbYfdNXlWRDR6cGt5dlE)


### Redis

**Workload:** 1 million

**No of threads:** 5 

![Redis Performance Comparison](https://docs.google.com/uc?id=0Bw5c4oycbYfdd2YtUDhpTmJUYkk)



[[Home]]