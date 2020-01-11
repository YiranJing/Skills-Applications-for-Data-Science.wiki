## Spark

Spark is a platform for cluster computing. Spark lets you spread data and computations over clusters with multiple nodes (think of each node as a separate computer). Splitting up your data makes it easier to work with very large datasets because each node only works with a small amount of data.

As each node works on its own subset of the total data, it also carries out a part of the total calculations required, so that both data processing and computation are performed in parallel over the nodes in the cluster. It is a fact that `parallel computation` can make certain types of programming tasks much faster. However, with greater computing power comes greater complexity.

[Guide to install Spark on PC](https://www.datacamp.com/community/tutorials/apache-spark-tutorial-machine-learning?utm_source=adwords_ppc&utm_campaignid=898687156&utm_adgroupid=48947256715&utm_device=c&utm_keyword=&utm_matchtype=b&utm_network=g&utm_adpostion=1t1&utm_creative=332602034343&utm_targetid=aud-299261629574:dsa-473406582395&utm_loc_interest_ms=&utm_loc_physical_ms=9071791&gclid=Cj0KCQiA89zvBRDoARIsAOIePbDGx6q0HtNTsOSXOw6IW_Hat2x3SRJjXsXps2dujrAtzm-_rI3bmsEaAkBLEALw_wcB#install)

[pyspark.sql module](https://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.functions.pandas_udf)

### Summary of my current finding:
Working on medium size csv dataset (~30MB) (My test cases are Out of Stock, and Rank analysis, which including lots of join and filter, working on default configuration without optimization turnning)
- Pyspark local computing is at least 3 times faster than Panda for data processing
- Sagemaker Pyspark is at least  2 times faster than Pyspark local computing
- Thus, `Sagemaker Pyspark` (medium instance) is around 7 times faster than panda local computing when processing on medium size dataset in my test projects. 
- [Can find my test projects here](https://github.com/YiranJing/Lagardere_CommercialAnalysis)

***
### Method 1: Local computing 
[Benchmarking Apache Spark on a Single Node Machine](https://databricks.com/blog/2018/05/03/benchmarking-apache-spark-on-a-single-node-machine.html): <br />
- Spark can often be faster, due to parallelism, than single-node PyData tools.
- Spark can have lower memory consumption and can process more data than laptop’s memory size, as it does not require loading the entire data set into memory before processing.
- Pandas UDFs in Spark 2.3 significantly boosted PySpark performance by combining Spark and Pandas. 

### Method 2: Amazon EMR (Recommend)
### Motivation:
Amazon EMR makes deploying Spark and Hadoop easy and cost-effective.
- [Build Amazon SageMaker notebooks backed by Spark in Amazon EMR](https://aws.amazon.com/blogs/machine-learning/build-amazon-sagemaker-notebooks-backed-by-spark-in-amazon-emr/)
- [Amazon SageMaker PySpark](https://github.com/aws/sagemaker-spark/tree/master/sagemaker-pyspark-sdk) 

#### Example of using S3 Select with Spark on Amazon EMR
**S3 Select**: With S3 Select, you can use a simple `SQL expression` to return only the data from the store you’re interested in, instead of retrieving the entire object. [Details](https://aws.amazon.com/blogs/aws/s3-glacier-select/). We shall consider using S3 Select if :
- Your query filters out more than half of the original data set.
- Your network connection between Amazon S3 and the Amazon EMR cluster has good transfer speed and available bandwidth. 


## Spark architecture
![Spark architecture](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/spark.jpg)

- HDFS: Hadoop Distributed File System
- **S3**: (Simple Storage Service) provided by Amazon, and it is free 
- YRAN: YARN Resource Manager/Scheduler. 
- **RDBMS**: Relational Database Management System

### What is Spark
`Apache Spark` is known as a fast, easy-to-use and general engine for big data processing that has built-in modules for streaming, SQL, Exploratory Data Analysis (EDA), feature extraction Machine Learning (ML) and graph processing. 

Spark relies on a Hadoop compliant filesystem to read a file.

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

### SparkSession
Main entry point for Spark functionality: it represents the connection to a Spark cluster and you can use it to `create RDDs` and to `broadcast` variables on that cluster. When you’re working with Spark, everything starts and ends with this SparkSession. Spark’s execution is `lazy execution`

### `SparkContext` Creating the connection
The first step in using Spark is connecting to a `cluster`. Creating the connection is as simple as creating an instance of the SparkContext class.

**We can think of the SparkContext as your connection to the cluster and the SparkSession as your interface with that connection.**

In practice, the `cluster` will be hosted on a remote machine that's connected to all other nodes. There will be one computer, called the `master` that manages splitting up the data and the computations. The master is connected to the rest of the computers in the cluster, which are called `worker`. The master sends the workers data and calculations to run, and they send their results back to the master. We can choice:
1. Run a cluster locally (local computer)
2. Connecting to another computer (Super-power calculation ability)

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

### Apache Arrow
```
pip install pyarrow
```
Apache Arrow is an in-memory columnar data format that is used in Spark to efficiently transfer data between JVM and Python processes. This currently is most beneficial to Python users that work with Pandas/NumPy data.

Arrow is available as an optimization when converting a Spark DataFrame to a Pandas DataFrame using the call `toPandas()` and when creating a Spark DataFrame from a Pandas DataFrame with `createDataFrame(pandas_df)`. 

[Functions in pyarraw](https://spark.apache.org/docs/latest/sql-pyspark-pandas-with-arrow.html)

***
Algorithm In Spark
## Transformation & Action
### `Map` vs `FlatMap`
In the Map or FlatMap, operation developer can define his own `custom business logic`. The same logic will be applied to `all` the elements of RDD. It applies to each element of RDD and it returns the result as new RDD. 

- But in `Map`, Map transforms an RDD of length N into another RDD of length N. The input and output RDDs will typically have the same number of records.
- `FlatMap` FlatMap allows returning `0, 1 or more elements` from map function. flatMap() transforms an RDD of length N into another RDD of length M.

### `Group` and `Cogroup`
The GROUP and COGROUP operators are identical but GROUP is used in statements involving one relation and COGROUP is used in statements involving two or more relations.
```python
"""
Equivalent to full outer join
"""
val myrdd1 = sc.parallelize(List((1,"physics"),(2,"sanskrit"),(3,"hindi"),(4,"ohysical"),(6,"computer")))
val myrdd2 = sc.parallelize(List((4,"english"),(5,"arts"),(6,"social"),(1,"bio"),(1,"chemistry")))
val result = myrdd1.cogroup(myrdd2)
result.collect
```

### Put a pandas DataFrame into a Spark cluster

- using the `.sql()` method: save it as a `temporary table`
- using the `.createTempView()` Spark DataFrame method
![](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/spark_figure1.png)

***
## Suggestions using spark
### Use Spark DataFrames
As you already read above, Spark DataFrames are optimized and therefore also faster than RDDs. Especially when you’re working with `structured data`(e.g. csv), you should really consider switching your RDD to a DataFrame.

### Don’t call collect() on large RDDs
By calling collect() on any RDD, you drag data back into your applications from the nodes. Each RDD element will be copy onto the single driver program, which will run out of memory and crash.

Other functions that you can use to inspect your data are `take()`, but also `countByKey()`, `countByValue()` or `collectAsMap()` can help you out. If you really need to take a look at the complete data, you can always write out the RDD to files or export it to a database that is large enough to keep your data.

### Filter/Reduce Your RDD Before Joining
You have a responsibility to build `efficient transformation chains`, too. Taking care of the efficiency is also a way of tuning your Spark jobs’ efficiency and performance. The join operation is one of the most expensive operations that you can use in Spark, so that’s why it makes sense to be wary of this. When you reduce the data before the join, you avoid shuffling your data around too much.

### Avoid groupByKey() on large RDDs
When you use groupByKey(), all `key-value pairs` are shuffled around in the cluster. A lot of unnecessary data is being transferred over the network. Additionally, this also means that if more data is shuffled onto a single machine than can fit in memory, the data will be spilled to disk. This heavily impacts the performance of your Spark job.

When you make use of reduceByKey(), for example, `sort` the pairs with the same key are already combined before the data is shuffled. Next, the `reduce function` is called again so that all the values from each partition are reduced.

### Broadcast Variables
Broadcast variables is a kind of `shared variable` allow the programmer to keep a read-only variable cached on each machine rather than shipping a copy of it with tasks. They can be used, for example, to give every node a copy of a large input dataset in an efficient manner. Spark also attempts to distribute broadcast variables using efficient broadcast algorithms to reduce communication cost.

Spark automatically broadcasts the common data needed by tasks within each stage. This means that explicitly creating broadcast variables is only useful when tasks across multiple stages need the same data or when caching the data in deserialized form is important.

### Avoid flatmap(), join() and groupBy() Pattern
When you have two datasets that are grouped by key and you want to join them, but still keep them grouped, use `cogroup()` instead of the above pattern.


***
## Spark SQL

### Tips for quiery optimization
https://www.datacamp.com/community/tutorials/apache-spark-python

### TurnOptimize Apache Spark Jobs
https://www.rea-group.com/blog/how-we-optimize-apache-spark-apps/
