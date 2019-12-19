Content: 
1. RDBMS
2. Distributed DBMS
3. AWS

***
### Relational Database Management System
refers to a database that stores data in a `structured format`, It is `relational` because the values within each table are related to each other. Tables may also be related to other tables. The relational structure makes it possible to run queries across multiple tables at once.
#### RDBMS for Lagardere Travel Retail
![Example of relation schema for lagardere](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/DBMS_example.jpg)

The advantage of using a relational schema in Lagardere:
1. We can save and link our **analysis** table over time.
2. **Visualization** anything by linking Database directly to dashboard
3. **Faster** to query/get data from TM1 since now we need much smaller table. And only few of them need to update frequently. 

***

## Distributed Data Processing
Up Coming !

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


