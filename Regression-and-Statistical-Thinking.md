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

In other words, the model error is the difference between the observed value and the predicted value. Predict accurately all the time is impossible. Not only irreducible error (white noise), but also because every model is wrong, the models are just useful tools to help us understanding the data in a better way. In the practice, we cannot control the white noise, what we can do is to find a good model that can mini reducible error. 

## Generalised Linear Models
这里写简单定义，为什么， 和链接

## Non-Parametric Regression
还没写！！


# Brief Introduction of Machine Learning
Create computer system (generally models) that does something well, and gets better when we have more data. 

### Warning!
- The model is deceptive if data does not represent population. (Data collection bias, missing value etc.)
- The model is useless if the future testing data is different a lot from the current training data (time difference is a common issue). Idealy, we split data random (70-80% as training data, 20-30% as testing, but in the practice, we using the past and current data to training model, and testing on the future data, so it is not random! )


## Family of models
Label data or not: 
1. **Supervised ML**: labelled response in the training data
   - Linear regression
   - KNN
2. **Un-supervised ML**: unlabelled response <br>
*For example, ebay want to get more information about online customers based on their purchase history (guess the gender, age, annual income etc.)*
   - Cluster analysis
3. **Semi-supervised ML**

The type of response:
1. **Regression**: (quantitative target)
2. **Classification**: (categorical target)
   - Supervised classification: Decision tree classifier, Logistic regression, KNN, 
   - Un-sepervised classification: Cluster analysis (K-means cluster, hierarchical cluster), Neural network (Auto-Encoding)

### Statistical Models
A statistical Model is a set of distributions, densities, or regression functions. A statistical model **incorporates assumptions** and **parameters**. Thus we must check assumptions (such as outlier diagnostics) after model learning, and **Parameter** is a quantity that indexes a set of distributions. 

We can think of parameters as numerical characteristics of a statistical model. 
1. **Parametric model**: <br>
A statistical model that can be described by a finite set of (fixed, unknown) parameters. 
- Con: Easy understanding
- Pro: Less flexible
2. **Non-Parametric model**:
No fixed model form here and the number of parameters in the parameter space grows with the size of training data.
- Example: KNN
- Con: Less assumptions and low bias
- Pro: 1. Hard to interpret. 2. Computationally intense, curse of dimensionality can occur. 3. Very sensitive to values.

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

- **Statistics**: One major task is to obtain information about population though analysis the of the sample.
- **Probability**: The mathematical language for quantify uncertainty.

### Statistical Inference
Statistical Inference is a the process of **using data analysis to deduce properties** of an underlying probability distribution. For example, we may want to infer some features of distribution F such as mean(conditional mean E(Y|X = x)). There are three types inferential problems:
1. (Point) estimation
2. Confidence Interval
3. Hypothesis testing 

#### Sample matter in the Inference
1. A simple is a good representation of the population (sample colllection)
2. There is an element **uncertainty** as to *how well* the sample represents the population. (sampling error, sampling variation, non-sample error) 
3. The way the sample taken is matter. 









