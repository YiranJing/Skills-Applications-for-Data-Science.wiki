Reference:
1. QBUS2820 
2. DATA1002
3. 


# Regression 
### Why regression
1. Study the relationship among variables (independent + dependent variables). 
2. Predict Y based on X.
3. Ask "what if" question: what happen for Y if conditions(X) changes. **Warning! the regression interpretation is not the same as causal interpretation,** we can only resolve causality problem by appropriate study design.

#### Predictive analysis VS causal analysis:
- Causal: If we do X=x, then we expected E(Y|X=x).
- Predictive: If we observe X=x, then we predict E(Y|X=x).
- Spurious regression: A spurious regression means the relationship specified in the regression does not exist, but the regression output fails to convey this fact (we think there is a signif- icant correlation and observe high R2 when in fact, the series are independent.)


### Regression Def
A regression model is a set of F_y|x(Y|X) (conditional distribution, statistical structure), where Y is the response, X is p-dimentional vectors.
- **Regression function**: mu(x) = E(Y|X), which is a conditional expectation. 
- **Goal**: Finded the best estimate hat_mu(x), mini assumptions of the conditional distribution F_y|x.

### Model error: 
**Total error = irreducible error + reducible error**
- **Irreducible error**: 这里没写
- **Reducible error**: 
   - **Bias**: how flexible the model is: For example, linear regression model has high bias, since it fits the straight line, but the data pattern might be more complicated. 
   - **Variance**: how close the model fits the data. (high variance can cause overfitting.)

In other words, the model error is the difference between the observed value and the predicted value. Predict accurately all the time is impossible. Not only irreducible error (white noise), but also because every model is wrong, the models are just useful tools to help us understand the data in a better way. In the practice, we cannot control the white noise, what we can do is to find a good model that can mini reducible error. 

## Linear Regression
### Why LR so popular:
1. 
2. 
3. 

### Improve LR: Linear model selection and regularisation
1. **Variable Selection**: identify a subset of predictors: forward selection, backward selection, stepwise selection.
2. **Regularisation (shrinkage)**: fit a model involving all the p predictors, but shrink the coefficients towards zero relative to OLS: Lasso, ridge etc
3. **Dimension reduction**:
Construct a set of m < p oredictors which are linear combinations of the original predictors. Fit the model by OLS on these new predictors


### Why Not the linear probability model? (For example, GLMs)
1. In most cases, the linearity assumption does not hold.
2. The linear probability approach is not robust to outliers.
3. Linear probate categorical probility does not generalised to categorical response with more than 2 classes.

The linearity is in terms of the coefficients βj’s, not the Xj’s

## Generalised Linear Model
这里写简单定义，为什么， 和链接

## Non-Parametric Regression
还没写！！

### Linear regression is not the philosopher's stone
Whether the variable influence the response, not related to if its coeffcient is 0 or not. In other words, the variable has a significant regression coefficient, it may not influence the response.

A variable with no influence can have a non-zero coefficient and The a variable has an insignificant regression coefficient, still can influence the response;  (e.g., because it is correlated with an omitted variable which does have influence).

(also wrong) If the input variables change, we can predict how much the response will change by plugging in to the regression. (no promising of causal relationship)

### Why the regression results can provide little or no evidence for the claims?
As the influential regression coefficient can have non-zero coefficients, in other words, whether the claim is true or false, the regression can easily have non-zero coefficient although non causal relation here. 

### The regression does is probabilistic prediction. 

A causal or counter-factual prediction would say what would happen if we made those variables take on those values. There may be no difference between selection and intervention, in which case regression can work as a tool for causal inference; 
but in general there is. Probabilistic prediction is a worthwhile endeavor, but it’s important to be clear that this is what regression does. There are techniques for doing actually causal prediction, We cannot thoughtlessly use regression for causal inference.

----
## Relationship between ML and Regression
Machine learning is a **practical activity** and statistics is a theoretical abstraction:
- Machine Learning is an algorithm that can learn from data without relying on rules-based programming.
- Statistical modeling is a formalization of relationships between variables in the data in the form of mathematical equations.
- "Traditional" linear regression may be considered by some Machine Learning researchers to be too simple to be considered "Machine Learning", and to be merely "Statistics". More advanced algorithms arise from linear regression, such as ridge regression, least angle regression, and LASSO, which are probably used by many Machine Learning researchers, and to properly understand them, you need to understand the basic Linear Regression.
---
# Brief Introduction of Machine Learning
Create computer system (generally models) that does something well, and gets better when we have more data.

Machine learning is the field of building algorithms that can learn patterns by themselves without being programmed explicitly. So machine learning is a family of techniques that can be used at the modeling stage of a data science project. 

### Warning!
- The model is deceptive if data does not represent population. (Data collection bias, missing value etc.)
- The model is useless if the future testing data is different a lot from the current training data (time difference is a common issue). Idealy, we split data random (70-80% as training data, 20-30% as testing, but in the practice, we using the past and current data to training model, and testing on the future data, so it is not random! )


## Family of models
Label data or not: 
1. **Supervised ML**: labelled response in the training data
   - The objective of the model is to learn the relationship between this outcome column and the other features
   - Regression Problem
     - Linear regression, Logistic regression etc.
   - Others
     - Decision tree, (Non-aprametric) KNN etc.
2. **Un-supervised ML**: unlabelled response <be>
   - Unsupervised learning is a type of algorithm that doesn't require any response variables at all. In this case, the model will learn patterns from the data by itself. 

   - This type of algorithm usually can *detect similarities* between variables or records, so it will try to group those that are very close to each other. This kind of algorithm can be used for clustering (grouping records) or dimensionality reduction (reducing the number of variables). **Cluster analysis** is very popular for performing customer segmentation, where the algorithm will look to group customers with similar behaviors together from the data. *For example, ebay want to get more information about online customers based on their purchase history (guess the gender, age, annual income etc.)*
   
3. **Reinforcement Learning**

Learns how to act in a specific environment based on the feedback it receives. You may have seen some videos where algorithms are trained to play Atari games by themselves. Reinforcement learning techniques are being used to teach the agent how to act in the game based on the rewards or penalties it receives from the game.

The type of response:
1. **Regression**: (quantitative target)
2. **Classification**: (categorical target)
   - Supervised classification: Decision tree classifier, Logistic regression, KNN, 
   - Un-sepervised classification: Cluster analysis (K-means cluster, hierarchical cluster), Neural network (Auto-Encoding)

### Statistical Models
A statistical Model is a set of distributions, densities, or regression functions. A statistical model **incorporates assumptions** and **parameters**. Thus we must check assumptions (such as outlier diagnostics) after model learning, and **Parameter** is a quantity that indexes a set of distributions. 

We can think of **parameters as numerical characteristics of a statistical model**. Note that the parameter(*theta*) is fixed, unknown quantity, while the estimator *hat(theta)* is random variable. 
1. **Parametric model**: <br>
A statistical model that can be described by a finite set of (fixed, unknown) parameters. 
- Con: Easy understanding
- Pro: Less flexible
2. **Non-Parametric model**:
No fixed model form here and the number of parameters in the parameter space grows with the size of training data.
- Example: KNN (the lower the K, the more flexible)
- Con: Less assumptions and low bias
- Pro: 1. Hard to interpret. 2. Computationally intense, curse of dimensionality can occur. 3. Very sensitive to values.

### Model selection:
1. **Parameter selection**
   Turning Hyper-parameters based on *Cross-Validation* on the validation set (bias-variance trade-off).<br>
We need validation set because, selecting a model based on training set can lead to overfiting, and using test set as validation means that we no longer have an independent set to evaluate out of sample performance. Domain knowledge also help sometimes.


2. **Variable selection**
   - Based on EDA, feature engineering and background knowledge. <br>
[Example](https://github.com/YiranJing/AWS-BigData-application/blob/master/AWS_SageMaker_CustomerChurn/notebook/ChurnDataAnalysis/Churn_Example.ipynb). I personally prefer this method, since the data info understanding is essential in decision making. 
   - Forward selection, backward selection, stepwise selection based on selection criteria (AIC, BIC, f-test etc.)


### Model comparison: 
In the model training process, we search among possible models in some families of models for one which is as good as possible. But the definition of "good" is tricky. There are main aspects we shall consider:
1. **Accuracy** (The lower the loss function, the better. MAE, MAPE, etc. )
2. **Interpretability**: Is it easy to understand? generally, the more complex, the harder to interpret. (this is the reason why linear regression is so popular)
3. **Robustness**: Is the model performance stable testing on the different(future) dataset?: 
4. **Efficiency**: Time complexity (time needed to train the model using the large dataset) is also important here.
5. **Model assumption**: To choose the right model, we must be aware of the *limits of models*: are model's assumptions satisfiable in the give dataset? (run residual diagnostic for example.) 

Unlike Kaggle competition, In the practice, we prefer the simpler model with good enough accuracy, and high interpretability. For example, in the multi-classification problem, logistic regression is much faster and easily interpretable, compared with the neural network, but the accuracy is lower. This is a kind of **Speed-Accuracy-complexity trade-off**.  



-------------------------
# Statistical Thinking

Want make decision on uncertainty => Using specific language => probability => models => make decision

- **Statistics**: The science of learning from data (or making sense out of data), and of measuring, controlling and communicating uncertainty
One major task is to obtain information about population though analysis the of the sample.
- **Probability**: The mathematical language for quantify uncertainty.
- **Sampling distribution**: The **distribution of estimator** hat(theta_n). Note that the sampling distribution is crucial in the statistical inference, as the properties of estimator are based on its distribution. **Asymptotically Normal** is very useful to draw conclusion based on sampling distribution. 

#### Warning! The sampling distribution is totally different from the distribution of the population from the dataset. 

### Statistical Inference
Statistical Inference is a the process of **using data analysis to deduce properties** of an underlying probability distribution. For example, we may want to infer some features of distribution F such as mean(conditional mean E(Y|X = x)). There are three types inferential problems:
1. (Point) estimation
2. Confidence Interval
   - The CI is random, not fixed, and it is not a probability statement about the parameter since the parameter is fixed!
   - Interpretation of CI: If we construct a large number of 95% CI for parameters with different data over time, then 95% of your interviews will contain the true parameter value.
3. Hypothesis testing 
   - Retaining the null hypothesis  does not mean that we found evidence in favour of it
   - **P_value** corresponds to the probability under H_0 of observing a value of the test statistic the same as or even more extreme than was observed. **Warning! the large P_value is not strong evidence in favour of H_0, but the lower P_value represent stronger statistics evidence against H_0**
   

#### Sample matter in the Inference
1. A simple is a good representation of the population (sample colllection)
2. There is an element **uncertainty** as to *how well* the sample represents the population. (sampling error, sampling variation, non-sample error) 
3. The way the sample taken is matter. 

### Statistical Significance is different from scientific, real-word significance.

Firstly, tests on individual coefficients can seem to contradict tests on groups of coefficients. every single coefficient in the model could be insignificant, while the model as a whole is highly significant (i.e., better than a flat line). 

Secondly, it’s worth thinking about which variables will show up as statistically significant. Remember that the t-statistic is the ratio of the estimated coefficient to its standard error. By formula, the variance of beta shrink as the sample size grows, so more and more variables will become significant as we get more data — but how much data we collect is irrelevant to how the process we’re studying actually works. 
Thirdly, High input variance and low correlation help us estimate the coefficient precisely, but, again, they have nothing to do with whether the input variable actually influences the response a lot.

Therefore, **The most important variables are not those with the largest-magnitude t statistics or smallest p-values**. it is never the case that statistical significance is the same as scientific, real-world significance. The most important variables are not those with the largest-magnitude t statistics or smallest p-values. 

Statistical significance (statistically detectable) is always about what “signals” can be picked out clearly from background noise. In the case of linear regression coefficients, statistical significance runs together the size of the coefficients, how bad the linear regression model is, the sample size, the variance in the input variable, and the correlation of that variable with all the others.









