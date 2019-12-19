Content: 
1. Relational Schema example 
2. Distributed Big-Data Analysis
2. Distributed Data Processing 
3. Distributed Data Flow Platforms
4. AWS

***
### Relational Schema Example  for Lagardere Travel Retail
![Example of relation schema for lagardere](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/DBMS_example.jpg)
The advantage of using a relational schema in Lagardere:
1. We can save and link our **analysis** table over time.
2. **Visualization** anything by linking Database directly to dashboard
3. **Faster** to query/get data from TM1 since now we need much smaller table. And only few of them need to update frequently. 

***
### Great idea of Distributed Big-Data
1. Stable Storage (HDFS) 
2. High-level Programming FrameWork (Hadoop MapReduce, Spark)
3. Distributed Data management <br />
- Sharding/Partition for Performance (Availablity, Consistency)
- Replication for availability
- Partition tolerance (Other groups keep going even a process fail)
4. Distributed Data Processing (_scale-out_) <br />
- Performance: Partition, Parallel Query Processing (`MapReduce`, `Distributed Join Algo`)
- Availability: Replication, handle failure.

### Goal of big data analysis 
Idea behind Hadoop and Spark 
1. **Scability**: Consistent time to processing data on different size dataset
<img src="https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/scability.jpg" width="700" height="400" />

2. **Reliability**: Partition for fail-safety
3. Eventually consistency (Consistency is not important here)


#### Relational Database Management System
refers to a database that stores data in a `structured format`, It is `relational` because the values within each table are related to each other. Tables may also be related to other tables. The relational structure makes it possible to run queries across multiple tables at once.

### Difference between Traditional/centralized DBMS and Distributed DBMS
<img src="https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/distributedDBMS.jpg" width="1000" height="700" />

***

## Distributed Data Processing
Nowadays, more and bigger businesses begin to use Distributed DBMS, even some startup, like Canva, also uses distributed DB. 

### Motivation
We are interested in big data processing by using **parallelisms** on a single/multiple node in a **multicore** machine (Higher Computing Power than personal PC/local machine). 

### Goals for distributed data processing:
#### Scale-Agnostic Data Management
- **Sharding** for performance (like map-reduce)
- **Replication** for availability (_system to always be available_)
#### Scale-Agnostic Data Processing
- Need to be able to **parallelize across lots of CPUs**
- We want the system to **always be available**
- We want the system to be elastic and scale up/down according to needs

### MapReduce 
MapReduce ((algorithm)) is similar to a **parallelized aggregation query/pipelined tasks**. That is, data is partitioned so we can work with it faster

#### Characteristic of Map Reduce
1. Input data partitioned so each worker only has to process part of the data in parallel 
2. `Materialization` approach to execution. 
3. Grouping/partitioning is done using sorting and merging 
4. It is optimized for a `shared-nothing architecture` 

**Materialization** means that persisting data back to the `disk` after a map or reduce action. 
#### Issues with MapReduce
1. Slow speed for data-processing due to Materialization. 
2. Doing joins and lots of other things are very tedious and verbose since only map and reduce command. 

#### HDFS(Hadoop File System) 
HDFS handles data by `data partitioning` and `data replication` for access and dealing with access. That is, range partition to blocks, and each block replicates across multiple Nodes.

### Conclusion:
1. **Spark is the ideal choice for big data processing**. <br />
Doing the same data-processing job, spark can work faster than Hadoop MapReduce since Spark processes data in main memory/random access memory (RAM).
2. **HDFS is ideal choice used for Distributed Data storage**!! <br />
Since HDFS handles data by data partitioning and data replication for access and dealing with access. It helps to abstract away how storage occurs.
3. [Apache Hadoop on Amazon for data storage](https://aws.amazon.com/emr/features/hadoop/)<br />
AWS can leverage Amazon S3 as your data layer for Hadoop. Amazon S3 is highly scalable, low cost, and designed for durability, making it a great data store for big data processing. 
4. [Azure provides HDFS as well](https://azure.microsoft.com/en-au/services/hdinsight/?&ef_id=CjwKCAiA3OzvBRBXEiwALNKDPyS7NowCdEuC-sNQ3j5lPe_AGQpHhpeY9KbqRYL68GDIwYRHSnpodRoCVrgQAvD_BwE:G:s&OCID=AID2000051_SEM_0p6g0lz7&MarinID=0p6g0lz7_324560549641_%2Bhadoop_b_c__61873178325_aud-390212648371:kwd-29890515822&lnkd=Google_Azure_Nonbrand&dclid=CjkKEQiA3OzvBRD_4r6UhdmInpABEiQAKwve1-imvgNyvlL9gpr2SOL7rCPjlX1Fh5WP4LwrXLKZVe7w_wcB)

## Distributed Data Flow Platforms
We are now looking towards alternative platforms for data processing.

### [Spark](https://github.com/YiranJing/Software-Engineering-for-Data-Science/wiki/Spark)



***


## AWS(Amazon Web Services)
The biggest provider of cloud services.
####  What is "the cloud"?
Simple definition: A network of remote servers hosted on the Internet to store, manage, and process data, rather than a local server or a personal computer.
####  Cloud Providers
- Amazon AWS
- Microsoft Azure
- Google

### Main service provided by AWS
- `Elastic Bean Stalk` - configure and deploy applications 
- `S3` - Simple Storage Service
- `Databases` - relational, NoSQL etc

### Amazon SageMaker
- jupyter notebook for building and deploy models (Not free, but fast, Cloud computing)

### AWS Lambda Function
AWS Lambda lets you focus on writing code and not dealing with annoying things. Just write some script (for example Python), give that code to Lambda, and it will `execute that code automatically` in the Cloud. You can `trigger` that code in a variety of ways: every minute, once a day, or when you uoload new files. The Example below is how to run a model automatically on a new dataset by using a `S3 put trigger`:
![AWS Lambda](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/aws%20lambda.png)



#### Security Services
All the services are available via the internet and access must be controlled. Cloud services usually provide sophisticated security services to manage the access.


