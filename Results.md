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

Gradient boosting had the best results in terms of MSE. 

## ***Random Forest***
<img width="748" height="455" alt="image" src="https://github.com/user-attachments/assets/8b42366f-7932-4510-b811-4378ace34580" />

Random forest provided useful importance metrics that may be corroborated with the other models.

## ***Linear Regression***
<img width="567" height="433" alt="image" src="https://github.com/user-attachments/assets/e829cd94-f6cf-47b7-b00c-f3d6dfcab9b1" />

Linear regression provided a great deal of charts and interpretable information to compare various features of the data and extrapolate insights.

## Overall

Overall, between these three models, Gradient Boosting is found to be the more preferable methodology thanks to it being very good with predictive performance. As a result, Gradient Boosting could help predict AI dependency more accurately. However, Linear Regression is good for its interpretive value and could help explain why anxiety could be a factor to AI dependency.