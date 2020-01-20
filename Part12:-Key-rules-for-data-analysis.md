# Key rules
There are useful rules/habits I learned during my data science internship.

### Content:
1. Apply Pareto principle (80/20 rule) in data task 🌟
2. Knowing what you are good at (talent) and can do well
2. Presentation/Communication with team members, managers.
2. Experiment-based decision in DS lifeCycle
3. Focus on data quality all the time
   - Time difference thinking in cross-sectional modelling
5. Consider the efficiency (Big-O) of algorithms
6. Form the habit to write test functions
   - Test cases helper: Find edge, corner and general test cases by excel functionality
7. Improve coding by review and reading others' code
   - Review code logic and try to re-design it
   - Try to use some new concepts we are not familiar with
   - Reading others' Code
***


## Apply Pareto principle (80/20 rule) in data task 

The Pareto principle states that roughly 80% of the effects come from 20% of the causes. In data analysis field, it means that we can resolve 80% problem, or gain 80% values from the main/top 20% issues, which is an **efficient and easy** way to resolve business problems.

In most data analysis cases, we always have lots of possible directions to explore/consider. If we want to cover most of them in the beginning, the problem will become very complex, time-consuming, and cannot guarantee that we can get a really good result by doing so. However, we can **identify and resolve the top 20% key issues first** after problem understanding and some data exploration. And generally, these top 20% issues are relatively easier to be resolved, compared to the left 80%. 

But apply the Pareto principle doesn't mean that we don't need to consider the problem in detail. By contrast, it **requires we have a really good understanding of the whole task and consider enough**. We can practice enhancing the ability to correctly identify the top 20% issue.

![](https://github.com/YiranJing/Skills-Applications-for-Data-Science/blob/master/image/resolveRightProblem.png)

Take my inventory optimization project as an example, my team considers time effect, sell margin effect, and inventory segmentation by unsupervised learning method in the beginning. Intuitively, all of them are important in business situations, but after I identify that they are not main effects in our situation by enough data exploration, I said we can ignore these factors first. By applying simple rules of comparing facing, capacity and monthly qty sold, we already find most of the issued items. Then adjust them to relatively reasonable levels after communication with store managers. Again, find the optimal level is hard, but find a relatively good enough solution is much easier.

Also, from the perspective of decision operators, rather than decision making, they are more happy to **fix the most serious (few) issues first**, rather than fix all issues at the first/same time. For example, if you let the store manager rearrange more than half of items's `facing` and `capacity`, it is lots of work to do and no one can justify it truly worth. Rather, suggest adjusting the capacity/depth of the items which have really bad sales and surplus capacity repeated every month. As most of inventory losses come from these few items, and they are relevantly easy to adjust. 

## Knowing what you are good at (your talent) and what you can do well
What you can be good at is super important, for good mood, passion, and confidence. But
- It is not easy/straightforward to realize what's their talent without self-experience. For example, people has no idea if he is good at doing research without real experience. 
- Also, we might misunderstand what we are good at, under the influence of expectations from ourselves/peers/society/culture etc. They are all not true without self-experience! 

**Listening to (and Trust) the true feelings of ourselves from multiple experiences** (from life, job, interns, volunteer, research). Then we can realize what we are able to do well! For example, during the processing working with different types of people, and work in different projects, through the feelings and comparisons with others, we can easily know what we are good at and be able to do well! 

<img src="https://github.com/YiranJing/Skills-Applications-for-Data-Science/blob/master/image/dothings.png" width="600" height="500" />


## Presentation/Communication with team members, managers.

#### Communication with team members:
- Be respect and friendly. There are some kinds of people we are not like to work with, but we must corporate well and happy. 
- Be patient to listen to their ideas/process, try to understand whatever we have better idea or not, evenif we disagree.

### (Haven't finish)
#### Communication with higher managers

#### Communication with 

***


## Experiment-based decision in DS lifeCycle
It actually another application of Pareto principle, in ML model-based cases.

The experiment-based decision for data engineering is more efficiency and secure way to handle the project. That is, using Feedback lifecycle (Purpose of MLflow usage):

Step 1: Do simple necessary data cleaning at the beginning, and then train model quickly (baseline: logistic, naive Bayes, and NN).
Step 2: based on model performance and comparison, thinking about why better/worse based on data pattern. After that, go back to step 1 to do another necessary data cleaning. i.e. Only focus on one most important issues each time, analysis, justify and check every decision I made. (Instead of concerning all kinds of data cleaning steps based on the EDA of raw input, since some of the cleaning needs lots of time to finish (e.g. fix all spelling mistakes, remedy inconsistent data issue), but no one knows if all of them are worth to do.)


## Focus on data quality all the time
I am not saying good model is not important, but data quality is the pre-condition of good prediction result. Apart from dealing with missing value and default value, discovering incorrect value and inconsistent value is more tricky. During NN model turning process, I realized that the noise and error in the data gives the implicit limitation of model performance, (*possible we can get an insensible incorrect model if the training data is further away from the unknown data in the future*). Therefore, I need to keep improving data quality in my mind. 
##### The ways to find and then fix incorrect values:
Some incorrect values are not easy to find and fix. There are some practical rules I learnt that can help discorver incorrect labels:
1. Analysis the FN predictions from the model. For example. If my model predict "Apple" to "Laptop" rather than "Fruit", then I use text similarity to search the whole dataset, also background/business knowledge to justify whether the original label is wrong.
2. Understand the whole system running rules to avoid change correct value to incorrect ones. Also these background knowlesge can help to fingure out some "dependent" observations. For example, 'financial service' observation and 'bank fee' observation can happen at the same time from the same transaction. Realize these invisible patterns based on different business models are important in DS works, for example, can help feature selection. 
### Time difference thinking in cross-sectional modelling
Data difference based on time line are common and important in the real world. Some possible reasons are: Company or governments changes their strategies, or customer behavors change. 

## Consider the efficiency (Big-O) of algorithms 
When we process big data, time efficiency is a key issue we need to concern. There are some point I found that can help to improve computing efficiency:
1. Using Spark dataframe rather than Panda to manipulate data. <br />
Based on my experiment, working on same process: one loop, filter and rename, Pyspark local computing can be 6 times faster than Pandas.
2. Try to use SQL Join, such as outer-join or cross-join instead of nest loop. And spark join is much faster than Panda join. 


## Form the habit to write test functions
Test our functions on both individual/corner cases and overall dataset as frequently as possible. It can help us to avoid many undetected mistakes and keep track of correction. For example: 
```python
def short_column(name : str) -> str:
    """
    Short SKU name by removing itemID
    """
    return name.split("-")[1]
assert short_column("AULS498076-Shepherds Hut") == "Shepherds Hut" # test on specific case

short_column_udf = udf(lambda name: short_column(name), StringType())
old_count = df.count()
df = df.withColumn("SKU", short_column_udf(col("SKU")))
assert df.count() == old_count, "Some error here" # test on overall dataset
```

### Test cases helper: Find edge, corner and general test cases by excel functionality
For the project using many complex joins/match, we need check enough test cases to ensure the correct result. However, it is not always easy to find general enough test cases. To find **dataset-representative test cases** based on the given dataset, we can use excel functionality, for example:
![](https://github.com/YiranJing/Skills-Applications-for-Data-Science/blob/master/image/excelExample.png)
Based on the joined pivot tables, we can quickly find the corner cases( the yellow cell). And then, we can describe these test cases using `pytest` function.

In other words, excel functionality can help us check in more detail if our coding result is same as excel, and can also help us to identify some situations we ignored before. **To ensure the project will avoid same kind of mistake forever, especially after someone change part of code in the future, we must write corresponding test functions to help us check automatically every time before running out the output data.**  

## Improve coding by review and reading others' code
It is a very very important and efficient way of improving coding writing skills, but I realized this until Jan 2020!  

#### Review code logic and try to re-design it
There are some prospects we can consider: 
1. Are my self-defined functions structured well?: <br />
e.g. Is there any function that should be separate further? 
2. Is the efficiency (Big-O) of algorithms can be improved? <br />
e.g. Can I replace nested loop by efficient join? <br />
e.g. Can I use other data structures to reduce running time? <br />
e.g. Can I remove the question using another but more efficient way? 
3. Add more useful test cases.

#### Try to use some new concepts we are not familiar with
For example, [dataclass](https://realpython.com/python-data-classes/) in python 3.7. It is easy to be understood, but the only way to know when and how to use it is by trying it in our daily work. 

#### Reading others' Code
We can realize what aspect we need to improve by reading others' code.

***
