## Spark

[Guide to install Spark on PC](https://www.datacamp.com/community/tutorials/apache-spark-tutorial-machine-learning?utm_source=adwords_ppc&utm_campaignid=898687156&utm_adgroupid=48947256715&utm_device=c&utm_keyword=&utm_matchtype=b&utm_network=g&utm_adpostion=1t1&utm_creative=332602034343&utm_targetid=aud-299261629574:dsa-473406582395&utm_loc_interest_ms=&utm_loc_physical_ms=9071791&gclid=Cj0KCQiA89zvBRDoARIsAOIePbDGx6q0HtNTsOSXOw6IW_Hat2x3SRJjXsXps2dujrAtzm-_rI3bmsEaAkBLEALw_wcB#install)

[Benchmarking Apache Spark on a Single Node Machine](https://databricks.com/blog/2018/05/03/benchmarking-apache-spark-on-a-single-node-machine.html): <br />
- Spark can often be faster, due to parallelism, than single-node PyData tools.
- Spark can have lower memory consumption and can process more data than laptop’s memory size, as it does not require loading the entire data set into memory before processing.
- Pandas UDFs in Spark 2.3 significantly boosted PySpark performance by combining Spark and Pandas. 


### Spark architecture
![Spark architecture](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/spark.jpg)

- HDFS: Hadoop Distributed File System
- **S3**: (Simple Storage Service) provided by Amazon, and it is free 
- YRAN: YARN Resource Manager/Scheduler. 
- **RDBMS**: Relational Database Management System

### What is Spark
`Apache Spark` is known as a fast, easy-to-use and general engine for big data processing that has built-in modules for streaming, SQL, Exploratory Data Analysis (EDA), feature extraction Machine Learning (ML) and graph processing. 

Spark relies on a hadoop compliant filesystem to read a file.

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

![Example of query optimizer](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/execution%20time%20spark.png) 

Apart from `build-in query optimizer`, there are some `query optimization algorithm` can speed up query (join strategy etc.)
 

#### [Spark vs. Hadoop MapReduce](https://www.xplenty.com/blog/apache-spark-vs-hadoop-mapreduce/#spark)
Apache Spark generally performs better than `Hadoop MapReduce`. Apache Spark processes data in random access memory (RAM), while Hadoop MapReduce persists data back to the disk after a map or reduce action.

`MapReduce` allows parallel processing of huge amounts of data. It breaks a large chunk into smaller ones to be processed separately on `different data nodes` and automatically gathers the results across the multiple nodes to return a single result.

***

## PySpark: big data processing, analysis and ML
Spark with Python through PySpark, the `Spark Python API` that exposes the Spark programming model to Python.
Support for: Data cleaning, EDA, ML model etc.

### Key concept in PySpark
The following concept are necessary before running Spark. 

### SparkSession
Main entry point for Spark functionality: it represents the connection to a Spark cluster and you can use it to `create RDDs` and to `broadcast` variables on that cluster. When you’re working with Spark, everything starts and ends with this SparkSession. Spark’s execution is `lazy execution`

#### Lazy execution
Lazy evaluation means the execution will not start until an `action is triggered`. 

### Spark APIs: RDD, Dataset and DataFrame
The Dataframe API was released as an abstraction on top of the RDD, followed by the Dataset API

In summary: 
1. RDD is type safety, but not optimized
2. DataFrame is optimized (fast), but not type safety
3. DataSet has some type safety and some optimization.

When shall we use DataFrame API:
1. When working with `structured data` and want `time-efficiency`.

### RDD API (Resilient Distributed Dataset)
It’s the original API (pretty low-level), an RDD is simply a set of Java or Scala objects representing data. 

Please keep in mind that `Don’t call collect() on large RDDs`, since we might not have enough memory for it. 

#### Two main characteristics:
1. compile-time `type safety` <br  />
Type safety means that the compiler will validate types while compiling, and throw an error if you try to assign the wrong type to a variable.
2. lazy: Save time and memory

#### Cons of RDDs: 
1. Easy to build inefficient transformation chains. 
2. Can not be optimized by Spark
3. Not Very Readable: thus it’s difficult to understand what is going on when you’re working with them

### DataFrame API
DataFrame API provides you with a higher-level abstraction that allows you to `use a query language` to manipulate the data. This higher-level abstraction is a `logical plan` that represents data and a schema. Then the logical plan will be converted to a physical plan for execution, and you let Spark figure out the most efficient way to do what you want to do.

#### Pros of DataFrame API
DataFrames are optimized, faster than RDDs and Dataset API in transforming data.

#### Cons of DataFrame API
you’ve lost compile-time type safety when you work with DataFrames.

### Dataset API
Dataset is a new interface added on top of RDD that provides the benefits of RDDs (`type safety`, ability to use powerful lambda functions) with the benefits of `Spark SQL's optimized execution engine`. 

#### Cons of DataSet API
We lose some optimizations than DataFrame since go a bit back to the advantage that RDDs offer. 

***
## Spark SQL

### Tips for quiery optimization
https://www.datacamp.com/community/tutorials/apache-spark-python
