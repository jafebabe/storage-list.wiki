### What is RDD
Resilient Distributed Datasets (RDDs), a distributed memory abstraction that allows programmers to perform in-memory computations on large clusters while retaining the fault tolerance of data flow models
like MapReduce. Formally RDD is read-only, partitioned collections of records. RDD is motivated by iterative computation and interactive data mining which performs well when state is saved in memory.

To provide fault tolerance, RDD is highly restricted form of shared memory. RDD is ready only can only be generated from other RDD through bulk operations. 

**Fault Tolerance**

RDD uses 'log' to keep the updates that the system has been taken.  Operations on RDD is well defined (like map, filter) which is so called 'transforms'.  So by remembering the transforms and the data set that used to build the RDD, failed/lost partition can be recovered.

### RDD Data Model

### RDD Implementation in Spark
In Spark, RDDs are represented by Objects and transformations are invoked on these objects. RDDs are lazily evaluated and can be cached and partitioned by users. RDDs can be cached either in memory or spilled to disk. 

* Partitioning

> RDDs allow users to optionally arrange the partition order by a certain key in the record. RDD currently support HashKey and RangeKey partitioning.

> Consistent Partition
 (?) 

* RDD vs Distributed Shared Memory 

### Reference

### worklog
#### debug Spark
- see https://github.com/apache/spark/tree/branch-2.0
* pull spark and unzip
* build spark by following command

 `build/mvn -DskipTests clean package`
* start spark from shell

 `./bin/spark-shell` 
 

