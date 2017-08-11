### What is RDD
Resilient Distributed Datasets (RDDs), a distributed memory abstraction that allows programmers to perform in-memory computations on large clusters while retaining the fault tolerance of data flow models
like MapReduce. RDD is motivated by iterative computation and interactive data mining which performs well when state is saved in memory.

To provide fault tolerance, RDD is highly restricted form of shared memory. RDD is ready only can only be generated from other RDD through bulk operations. 

**Fault Tolerance**
RDD uses 'log' to keep the updates that the system has been taken.  Operations on RDD is well defined (like map, filter) which is so called 'transforms'.  So RDD only needs to log the transforms and the data set that used to generate the RDD.    

### RDD Data Model

### RDD Implementation in Spark

### Reference
