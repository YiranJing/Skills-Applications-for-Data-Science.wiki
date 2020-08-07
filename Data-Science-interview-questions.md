The questions might be asked in the inverview

## Regression

### What's the logistic regression model?
Logistic regression model assumes that Y|X = x ~ **Bernoulli distribution**, whereby the probability p(x) is given by the **logistic function transformation** of the **linear probability model**

### Purpose of robust regression
Estimation based on squared loss does badly when outliers present, since OLS is sensitive to the outliers. By contrast, we can use for example [Huer loss](https://en.wikipedia.org/wiki/Huber_loss) or [Least trimmed Square](https://en.wikipedia.org/wiki/Least_trimmed_squares)

### What is the difference between ML and regression? 
- Linear regression is an algorithm that can be used in machine learning: Linear regression is a technique, while machine learning is a goal that can be achieved through different means and techniques using (big) data.
- Common view is that machine learning made up of 4 areas: 1) Dimensionality Reduction; 2) Clustering; 3) Classification; 4) Regression

### Gauss-Markov Theorem
[中文版解释：关键词 最佳线性无偏估计， 最小二乘法](https://www.jianshu.com/p/b49f28b1b98c)

### Difference Between Statistics and Machine Learning
- The major difference between machine learning and statistics is their purpose. Machine learning models are designed to make the most accurate predictions possible. Statistical models are designed for inference about the relationships between variables.
- Machine Learning is built upon Statistics


## Loss function
### [Softmax function VS sigmoid function](https://www.quora.com/Why-is-it-better-to-use-Softmax-function-than-sigmoid-function#:~:text=In%20the%20binary%20classification%20both,classification%20we%20use%20Softmax%20function.&text=Softmax%20is%20a%20generalization%20of%20the%20sigmoid%20function.&text=If%20the%20number%20of%20classes,same%20as%20the%20sigmoid%20function.)
1. softmax function ensures that the 
   - conditional class probabilities are in the (0, 1) interval 
   - and that the total probability adds up to one
2. Sigmoid or softmax both can be used for binary (n=2) classification. Sigmoid function is the special case of Softmax function where the number of classes are 2.

### Describe Lasso and Ridge, and their difference. 
Ridge is L1, and lasso is L2. Ridge do variable selection.


## Dimensional Reduction


### What are dimension reduction methods for regression
- Reduce the number of predictors p.
- Build M linear combinations of the predictors,

### What's the PCA? 
- Principal Component Analysis (PCA) is a popular way of deriving **a set of low dimensional set of features** from a large dimensional set of variables. In our setting, we want to use PCA to reduce the dimension of the N × p design matrix X.
- The first m principal components of the design matrix X provide **the best m-dimensional linear approximation** to it, in the sense of **capturing variation** in the predictor data.
- Building M < p transformed variables which are **linear combinations (projections)** of the predictors. We then fit a linear regression of the response on the new variables. The **reduction in variance** compared to OLS can be substantial when M << p.
- The number of principal components is typically chosen by **cross-validation**.
******************************************************
- Looking at variance and constructing components.
- **first principal component**: first principal component of X as the linear combination: z1 = b_11*x_1 + b_21*x_2 + ... b_p1*x_p, such that z1 has **largest sample variance** among all linear combinations whose coefficients satisfy the sum of (b_1i)^2 = 1. where i = 1, 2, ...p.
- **The m-th principal component** of X is the linear combination zm = b_1m*x_1 + b_2m*x_2 + ... b_pm*x_p, such zm has largest sample variance among all linear combinations that are **orthogonal to z1, . . . , zm−1** and satisfy ||b1||2 + ... + ||bm||2 = 1.


### principal components regression(PCR)
The principal components regression (PCR) method consists of running a regression of Y on the first m principal components of X.The PCR method implicitly assumes that directions of highest variance in X are the ones most associated with the response.

##### PCR steps:
1. we first center and standardise all the predictors.
2. Use PCA to obtain z1,...,zp, the p principal components of the design matrix X.
3. for m = 1,...,p do:
   1. Regress the response y on z1,...,zm (the first m principal components) by OLS and call it Mm.
4. end for
5. Select the best model out of M1, . . . , Mp by **cross-validation**.


## Optimization methods
### Explain the Quasi-Newton method (拟牛顿法)


## Machine Learning 


### What is the difference between bagging and boosting?  
- Bagging and Boosting are similar in that they are both **ensemble techniques**, where a set of weak learners are combined to create a strong learner that obtains better performance than a single one:
   - Bagging and Boosting get N learners by generating additional data in the training stage. N new training data sets are produced by random sampling with replacement from the original set. By sampling with replacement some observations may be repeated in each new training data set.

- Bagging is a way to **decrease the variance** in the prediction by generating additional data for training from dataset using combinations with repetitions to produce multi-sets of the original data (**the objective is to create several subsets of data from training sample chosen randomly with replacement**).
- Boosting is an **iterative technique** which adjusts the weight of an observation based on the last classification. The goal is to **improve the accuracy** from the prior learner. Methods used **Gradient descent**
- In the case of Bagging, any element has the same probability to appear in a new data set. However, for Boosting the observations are weighted and therefore some of them will take part in the new sets more often. i.e. While the **training stage is parallel for Bagging** (i.e., each model is built independently), **Boosting builds the new learner in a sequential way** (i.e., In Boosting algorithms each classifier is trained on data, taking into account the previous classifiers’ success. After each training step, the weights are redistributed. Misclassified data increases its weights to emphasise the most difficult cases. In this way, subsequent learners will focus on them during their training.) 

### How can you select k for k-means? 
1. background knowledge 
2. **elbow method**(the percentage of variance explained) to select k for k-means clustering

### In which condition k-means does not work properly 
1. The incorrect choice of k, or clustering non-clustered data (incorrect choice of model)
2. Sensitive to scale. Rescaling your datasets will completely change results
3. Unevenly Sized Clusters: **minimize the within-cluster sum of squares**, the k-means algorithm gives more "weight" to larger clusters. In practice, that means it's happy to let that small cluster end up far away from any center, while it uses those centers to "split up" a much larger cluster.

 

### How do you build a [random forest](https://www.simplilearn.com/tutorials/machine-learning-tutorial/random-forest-algorithm) model
A random forest is built up of a number of decision trees. If you split the data into different packages and make a decision tree in each of the different groups of data, the random forest brings all those trees together. In general, the more number of decision tree, the more robust the prediction and thus higher accuracy. The forest choice the classification having the most votes over all trees. In regression, taking the average of the outputs. This algo is good for classification, not regression.
##### Steps to build a random forest model:
1. Randomly select 'k' features from a total of 'm' features where k << m
2. Among the 'k' features, calculate the node D using the best split point
3. Split the node into daughter nodes using the best split
4. Repeat steps two and three until leaf nodes are finalized 
5. Build forest by repeating steps one to four for 'n' times to create 'n' number of trees 

### How can you avoid the overfitting? 
1. Keep the model simple—take fewer variables into account
2. Use cross-validation techniques, such as k folds cross-validation
3. Use regularization techniques, such as LASSO, ridge.

### You are given a data set consisting of variables with more than 30 percent missing values. How will you deal with them?
Remove, filling in mean, or median. also check the background infor for the reason of these missing values.

### How do you handle outliers  
1. If the outlier seems to be due to a mistake:
   - Drop the outlier records
   - Assign a new value
2. If the outlier is not mistake:
   - Try a transformation (e.g. log transformation)
   - Using algorithms that are less affected by outliers: robust regression tech, random forests etc.
   - Cap your outliers data. (e.g. cap the income value at a level that keeps that intact.)

### How should you maintain a deployed model?
1. monitor their performance accuracy using new data or change something 2. Evaluate loss matrix and compared with other models  

### How can a time-series data be declared as stationery?
It is stationary when the properties the series are constant with time: stable variance and mean (no trend for example)

### Which algorithms can be used for inputting missing values of both categorical and continuous variables?
The K nearest neighbor algorithm can be used because it can compute the nearest neighbor and if it doesn't have a value, it just computes the nearest neighbor based on all the other features. 

### Below are the eight actual values of the target variable in the train file. What is the entropy of the target variable?
[0, 0, 0, 1, 1, 1, 1, 1] 
The target variable, in this case, is 1. 
The formula for calculating the entropy is: Putting p=5 and n=8, we get 
`Entropy = E(-log(P(x))) = -5/8 log(5/8) - 3/8 log(3/8)`
- the entropy of a random variable is the average level of "information", "surprise", or "uncertainty" inherent in the variable's possible outcomes

### one-way ANOVA
one-way analysis of variance (abbreviated one-way ANOVA) is a technique that can be used to compare means of two or more samples (using the F distribution). This technique can be used only for numerical response data, the "Y", usually one variable, and numerical or (usually) categorical input data, the "X", always one variable, hence "one-way".

### Explain [gradient descent](https://ml-cheatsheet.readthedocs.io/en/latest/gradient_descent.html)
- a `first-order iterative` optimization algorithm for finding a `local minimum` of a differentiable function
- Gradient descent is an optimization algorithm used to minimize some function by iteratively moving in the direction of steepest descent as defined by the negative of the gradient (decreases the cost function as quickly as possible). In machine learning, we use gradient descent to update the parameters of our model
- Learning rate: The size of these steps
### Do gradient descent methods always converge to similar points?
They do not, because in some cases, they reach a local minima or a local optima point.

### What is the law of large numbers?
It states that the sample mean, sample variance and sample standard deviation converge to what they are trying to estimate.


### What are the confounding variables?
These are extraneous variables in a statistical model that correlates directly or inversely with both the dependent and the independent variable.

## DataBase
### What is star schema?
- The central table is a fact table, with stars are dimensional table with hierarchy relationships. 

### [DDL 基础语法](https://www.guru99.com/alter-drop-rename.html#:~:text=The%20rename%20command%20is%20used,data%20is%20contained%20within%20it.&text=The%20rename%20command%20has%20the,%60current_table_name%60%20TO%20%60new_table_name%60%3B)
```
ALTER TABLE `table_name` ADD (COLUMN) `column_name` `data_type`;
ALTER TABLE `table_name` ADD (`column_name` `data_type`);

ALTER TABLE `members` DROP COLUMN `credit_card_number`;

DROP TABLE `sample_table`; # DROP a table from Database;

RENAME TABLE `current_table_name` TO `new_table_name`; # rename a column;

# Change the field name from "full_names" to "fullname
# Change it to char data type with a width of 250
# Add a NOT NULL constraint
ALTER TABLE `members` CHANGE COLUMN `full_names` `fullname` char(250) NOT NULL; 

ALTER TABLE `members`MODIFY `fullname` char(50) NOT NULL; # mitting the field name from the CHANGE statement will generate an error

```