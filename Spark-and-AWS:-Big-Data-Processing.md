## Spark

### What is Spark
`Apache Spark` is known as a fast, easy-to-use and general engine for big data processing that has built-in modules for streaming, SQL, Exploratory Data Analysis (EDA), feature extraction Machine Learning (ML) and graph processing. 

### Spark Advantage
#### 1. Free 
#### 2. Storage: Safety, Distributed system,  Failure Tolerance, Security ？？？
#### 3. Speed for data Processing
Spark enables applications running on Hadoop to run up to 100x faster in memory and up to 10x faster on disk. Spark achieves this by `minimising disk read/write` operations for intermediate results and storing in memory and perform disk operations only when essential. Spark achieves this using DAG, `query optimizer` and highly optimized physical execution engine.

Example of query optimizer:
![](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/execution%20time%20spark.png)

#### [Spark vs. Hadoop MapReduce](https://www.xplenty.com/blog/apache-spark-vs-hadoop-mapreduce/#spark)
Apache Spark generally performs better than `Hadoop MapReduce`. Apache Spark processes data in random access memory (RAM), while Hadoop MapReduce persists data back to the disk after a map or reduce action.

`MapReduce` allows parallel processing of huge amounts of data. It breaks a large chunk into smaller ones to be processed separately on `different data nodes` and automatically gathers the results across the multiple nodes to return a single result.

2. 

### Spark architecture
![](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/spark.jpg)

- HDFS: Hadoop Distributed File System
- **S3**: Amazon S3 is free (Cloud storage)
- YRAN: YARN Resource Manager/Scheduler. 
- **RDBMS**: Relational Database Management System: refers to a database that stores data in a `structured format`, It is `relational` because the values within each table are related to each other. Tables may also be related to other tables. The relational structure makes it possible to run queries across multiple tables at once:

在这里插入画的图！！！！


### PySpark: big data processing, analysis and ML
Spark with Python through PySpark, the `Spark Python API` that exposes the Spark programming model to Python.
#### limitation of pyspark for ML:
1. large enough basic ML model library
2. For complicated cases, we can link it to AWS (other Cloud computing service, no-free)


