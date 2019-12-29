### Content: 
1. AWS introduction
1. AWS Sagemaker
2. AWS Lambda
3. AWS Forcast for time-series forcast
4. AWS EMR for Spark application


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

***

## Amazon SageMaker
- jupyter notebook for building and deploy models (Not free, but fast, Cloud computing)

[My notes of training and deploy model using Sagemaker](https://github.com/YiranJing/AWS-application/blob/master/AWS_SageMaker_CustomerChurn/SageMakerNotes/TrainDeployBuildinModel.pdf)
***

## AWS Lambda Function
AWS Lambda lets you focus on writing code and not dealing with annoying things. Just write some script (for example Python), give that code to Lambda, and it will `execute that code automatically` in the Cloud. You can `trigger` that code in a variety of ways: every minute, once a day, or when you uoload new files. The Example below is how to run a model automatically on a new dataset by using a `S3 put trigger`:
![AWS Lambda](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/aws%20lambda.png)

[My notes and coding example of lambda function to call batch transformation](https://github.com/YiranJing/AWS-application/blob/master/AWS_lambda_callBatch_CustomerChurn/Lambda_Function_Batch_notes.pdf)

[My notes and coding example of lambda function using in-point transformation](https://github.com/YiranJing/AWS-application/blob/master/AWS_lambda_Inpoint_CustomerChurn/Lambda_Function_Notes.pdf)

***

## AWS forecast
A powerful ML tools for time series forecasting. It can combine time series data with cross-sectional data, and holiday effect. Moreover, it supports some advanced ML algorithms, such as [deepAR](https://docs.aws.amazon.com/forecast/latest/dg/aws-forecast-recipe-deeparplus.html#aws-forecast-recipe-deeparplus-how-it-works). 

[My notes and coding example of AWS forecast](https://github.com/YiranJing/AWS-application/tree/master/AWS_Forecast_GolfwithWeather) 


***
## Amazon EMR 
### Motivation:
Amazon EMR makes deploying Spark and Hadoop easy and cost effective.
### what is EMR? 
EMR provides a **managed Hadoop framework** that makes it easy, fast, and cost-effective to process vast amounts of data across dynamically scalable Amazon EC2 instances, we can then run distributed frameworks such as `Apache Spark` in EMR, and interact with data in other AWS data stores such as `Amazon S3`.
- [A 3 mins video of Amazon EMR introduction](https://www.youtube.com/watch?v=QuwaBOESGiU) 🌟Watch this can give you a quick understanding of the benefit of Amazon EMR for Spark/hadoop application.
- [Price](https://aws.amazon.com/emr/pricing/?nc=sn&loc=4)

[Using S3 Select with Spark to Improve Query Performance](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-spark-s3select.html) 
