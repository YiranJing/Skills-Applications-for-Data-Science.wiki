The questions might be asked in the inverview

## Regression

#### What's the logistic regression model?
Logistic regression model assumes that Y|X = x ~ **Bernoulli distribution**, whereby the probability p(x) is given by the **logistic function transformation** of the **linear probability model**

#### Purpose of robust regression
Estimation based on squared loss does badly when outliers present, since OLS is sensitive to the outliers. By contrast, we can use for example [Huer loss](https://en.wikipedia.org/wiki/Huber_loss) or [Least trimmed Square](https://en.wikipedia.org/wiki/Least_trimmed_squares)


## Loss function
#### [Softmax function VS sigmoid function](https://www.quora.com/Why-is-it-better-to-use-Softmax-function-than-sigmoid-function#:~:text=In%20the%20binary%20classification%20both,classification%20we%20use%20Softmax%20function.&text=Softmax%20is%20a%20generalization%20of%20the%20sigmoid%20function.&text=If%20the%20number%20of%20classes,same%20as%20the%20sigmoid%20function.)
1. softmax function ensures that the 
   - conditional class probabilities are in the (0, 1) interval 
   - and that the total probability adds up to one
2. Sigmoid or softmax both can be used for binary (n=2) classification. Sigmoid function is the special case of Softmax function where the number of classes are 2.



## Dimensional Reduction

#### What are dimension reduction methods for regression
- Reduce the number of predictors p.
- Build M linear combinations of the predictors,

#### What's the PCA? 
- PCA is a way of dimensional reduction method
- Looking at variance and constructing components.

#### 


