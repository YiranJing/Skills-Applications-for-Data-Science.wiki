Reference:
1. QBUS2820 
2. DATA1002
3. 





## Machine Learning
Create computer system (generally models) that does something well, and gets better when we have more data. 

### Warning!
- The model is deceptive if data does not represent population. (Data collection bias, missing value etc.)
- The model is useless if the future testing data is different a lot from the current training data (time difference is a common issue). 



### Model comparison: 
In the model training process, we search among possible models in some family of models for one which is as good as possible. But the definition of "good" is tricky. There are main aspects we shall consider:
1. **Accuracy** (The lower the loss function, the better. MAE, MAPE, etc. )
2. **Interpretability**: Is it easy to understand? generally, the more complex, the harder to interpret. (this is the reason why linear regression is so popular)
3. **Robustness**: Is the model performance stable testing on the different(future) dataset?: 
4. **Efficiency**: Time complexity (time needed to train the model using the large dataset) is also important here.
5. **Model assumption**: To choose the right model, we must be aware of the *limits of models*: are model's assumptions satisfiable in the give dataset? (run residual diagnostic for example.) 

Unlike Kaggle competition, In the practice, we prefer the simpler model with good enough accuracy, and high interpretability. For example, in the multi-classification problem, logistic regression is much faster and easily interpretable, compared with the neural network, but the accuracy is lower. This is a kind of *Interpretability-accuracy trade-off*.  
















