The questions might be asked in the inverview

## Regression

### What's the logistic regression model?
Logistic regression model assumes that Y|X = x ~ **Bernoulli distribution**, whereby the probability p(x) is given by the **logistic function transformation** of the **linear probability model**

### Purpose of robust regression
Estimation based on squared loss does badly when outliers present, since OLS is sensitive to the outliers. By contrast, we can use for example [Huer loss](https://en.wikipedia.org/wiki/Huber_loss) or [Least trimmed Square](https://en.wikipedia.org/wiki/Least_trimmed_squares)

### What is the difference between ML and regression? 
- Linear regression is an algorithm that can be used in machine learning: Linear regression is a technique, while machine learning is a goal that can be achieved through different means and techniques using (big) data.
- Common view is that machine learning made up of 4 areas: 1) Dimensionality Reduction; 2) Clustering; 3) Classification; 4) Regression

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

