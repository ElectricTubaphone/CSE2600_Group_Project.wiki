To evaluate the relationship between AI dependency in students and the academic and psychological factors, we used three machine-learning models: Linear Regression, Random Forest and Gradient Boosting. Each model gave a different outlook on the given dataset. Here are the results:


Model Performance Summary (Model, Evaluation Metric, Result)
***
Linear Regression | Training MSE | 2.642
***
Linear Regression | Testing MSE | 2.698
***
Random Forest | Log Loss | -86 (reported)
***
Gradient Boosting | Final MSE | 2.548
***

The models were evaluated through Mean Squared Error (MSE), which measures the average squared difference between predicted values and actual values. A lower MSE means a model had the better predictive performance. Here, Gradient Boosting and Linear Regression produced values between 2 and 3 on a 10-point dependency scale. Overall, these three models have shown that machine learning can be useful for providing insight between AI dependency as perceived and academic/psychological factors. Where Linear Regression provides an interpretable framework for examining individual relationships, Random Forest offers a second method to estimate feature importance. Meanwhile, Gradient Boosting demonstrates very good results in predictive performance when using MSE.


## ***Gradient Boosting***
<img width="671" height="659" alt="image" src="https://github.com/user-attachments/assets/8d4676ea-0148-4c4a-9e5b-15e58a9823bc" />
