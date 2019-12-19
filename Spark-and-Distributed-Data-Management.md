## Spark

[Guide to install Spark on PC](https://www.datacamp.com/community/tutorials/apache-spark-tutorial-machine-learning?utm_source=adwords_ppc&utm_campaignid=898687156&utm_adgroupid=48947256715&utm_device=c&utm_keyword=&utm_matchtype=b&utm_network=g&utm_adpostion=1t1&utm_creative=332602034343&utm_targetid=aud-299261629574:dsa-473406582395&utm_loc_interest_ms=&utm_loc_physical_ms=9071791&gclid=Cj0KCQiA89zvBRDoARIsAOIePbDGx6q0HtNTsOSXOw6IW_Hat2x3SRJjXsXps2dujrAtzm-_rI3bmsEaAkBLEALw_wcB#install)

### Spark architecture
[Spark architecture](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/spark.jpg)

- HDFS: Hadoop Distributed File System
- **S3**: (Simple Storage Service) provided by Amazon, and it is free 
- YRAN: YARN Resource Manager/Scheduler. 
- **RDBMS**: Relational Database Management System

### What is Spark
`Apache Spark` is known as a fast, easy-to-use and general engine for big data processing that has built-in modules for streaming, SQL, Exploratory Data Analysis (EDA), feature extraction Machine Learning (ML) and graph processing. 

#### Resilient Distributed Dataset (RDD)
`Fault-tolerance`(are designed to handle worker node failure) and `in-memory storage` abstraction. We don't care where the data is stored. 

An RDD simply represents data but it’s not one object, a collection of records, a result set or a data set. That is because it’s intended for data that resides on multiple computers: a single RDD could be spread over thousands of Java Virtual Machines (JVMs), because Spark automatically partitions the data under the hood to get this parallelism.

We can transform data in stable storage using data flow operators such as (map, filter, group-by etc). Hence, we have alot of abstractions on how we can now process the data of interest.

### Why we need Spark (Advantage)
#### 1. **Free** 
#### 2. **Storage**: 
`Failure Tolerance` (No failure), Security
#### 3. **Speed** for data Processing by in-memory processing: 
Spark enables applications running on Hadoop to run up to 100x faster in memory and up to 10x faster on disk. Spark achieves this by `minimizing disk read/write` operations for intermediate results and storing in memory and perform disk operations only when essential. Spark achieves this using DAG, `query optimizer` and highly optimized physical execution engine.

[Example of query optimizer](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/execution%20time%20spark.png) 

Apart from `build-in query optimizer`, there are some `query optimization algorithm` can speed up query (join strategy etc.)
 

#### [Spark vs. Hadoop MapReduce](https://www.xplenty.com/blog/apache-spark-vs-hadoop-mapreduce/#spark)
Apache Spark generally performs better than `Hadoop MapReduce`. Apache Spark processes data in random access memory (RAM), while Hadoop MapReduce persists data back to the disk after a map or reduce action.

`MapReduce` allows parallel processing of huge amounts of data. It breaks a large chunk into smaller ones to be processed separately on `different data nodes` and automatically gathers the results across the multiple nodes to return a single result.

***

### PySpark: big data processing, analysis and ML
Spark with Python through PySpark, the `Spark Python API` that exposes the Spark programming model to Python.
Support for: Data cleaning, EDA, ML model etc.
#### limitation of pyspark for ML:
1. Limited but large enough basic ML library
2. For complicated cases, we can link it to AWS (other Cloud computing service, no-free)

