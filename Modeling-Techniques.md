## **Three Models**
To study the data, we used three types of models: Linear Regression, Random Forest, and Gradient Boosting. The first two (Linear Regression and Random Forest) provided benefit from a data-interpretation standpoint, and the third (Gradient Boosting) allowed us to explore another avenue of making a predictive model for the purpose of identifying how the Perceived AI Dependency metric works based on certain inputs.

One thing to note in our various models was that, for the predictive models, predictions had an MSE between 2 and 3, for a 10 point scale. This means that a significant percent of the predictions would be below the square root of 3 (1.732), since we are working in the real numbers. No negative values can be found in the Residual Sum of Squares, so it must be that at least fifty percent of the residuals were within ~1.732 of the target.

Depending on context, this could make this a good model choice for applications, provided that the data the model was trained on was trustworthy (which we discuss in the data section). We only need the predictions to be so close, because a difference of 1 or 2 doesn't matter so much when we have that both (1) it isn't clear that individual poll respondents would have precision to 1 or 2 points, if that's even well-defined, and (2) most likely, a model like this would be used for estimating probability of overdependence, or in any event higher, medium, a lower dependence. With regard to (2), it would alternatively have been a good approach to interpret the predictions categorically and separate the outcomes into low, medium, and high dependence. We however interpreted it on a linear scale, which allowed for the use of the linear regression model, which has the feature that one can ascertain coefficients for various input arguments.

### **Linear Regression**
Linear regression is a good model for studying the data at hand because it is possible to predict according to a scale, which allows one to focus the model to more exact results and extract more precise information about the data. It also allows one to plot predicted values of an input variable against the output variable, and to plot target values of an input variable against the output variable, which allows on to analyze how the algorithm performs on average for each possible input value. This proves useful in identifying and working with non-linear effects, and we used it to create an "Anxiety-Spline", which it a square spline of the Anxiety During Exams feature that only extends for higher values of anxiety (which is measured on a scale up to 10).

We used the input variables:
_Pre-Semester GPA, Institutional Ban, Institutional Citations, Anxiety Level During Exams, Anxiety Spline, Burnout Risk High, Burnout Risk Medium, GPA Change_

Burnout_Risk_High and Burnout_Risk_Medium are just categorical variables that are only true when the burnout variable is set to High or Medium (respectively). (Burnout risk has a three point setting, and burnout risk high may have a much higher risk of being linked to Perceived AI Dependency than burnout risk medium)

Institutional_Ban and Institutional_Citations are both categorical variables which interpret the setting Institutional Policy is set to. These correspond to have a ban on AI use, and allowing AI use with citations. There appeared to have a much lesser effect on outputs.

MSE train: 2.642
MSE test: 2.698

### **Random Forest**
Random Forest was chosen to get another perspective on the data. What we got from it was the importance estimations for Predicting AI Dependency.

We gave the following independent variables into Random Forest (the target variable was Perceived AI Dependency):

_Major Category, Year of Study, Pre-Semester GPA, Traditional Study Hours, Institutional Policy, Anxiety Level During Exams, Post Semester GPA, Skill Retention Score, Burnout Risk Level_

Each of the variables that contained string data were converted into a scale with as many points as there were distinct strings. This seemed suitable at the time, because random forests segment the data into distinct regions, and so it was expected that the Random Forest could just work around the different regions. That said, it might have been better to create dummy variables for each distinct string in each variable. It might have been better to keep the variables identical with the linear regression model, too.

The parameters we used for the model were:
n_estimators = 100
max_depth = 8
min_samples_leaf = 1

Which we arrived at with some tuning, but tuning could have been optimized (for example, although increasing min_samples_leaf didn't significantly modify results, is it possible that that's because we didn't adequately adjust the other parameters to make room for a min_sample_leaf change to be substantial?)

The log loss turned out to be -86, although this doesn't definitively rule on how the model performs.

### **Gradient Boosting**
Gradient Boosting is a good predictive framework. It was used with the following variables:

_Major Category, Year of Study, Pre-Semester GPA, Traditional Study Hours, Institutional Ban, Institutional Citations, Anxiety Level During Exams, Post Semester GPA, Skill Retention Score, Burnout Risk High, Burnout Risk Medium_

We narrowed down the hyperparameters by first broadly searching and then narrowing in the endpoints. First we searched broadly in one range, and then we found that estimated hyperparameters were at the end points, so we searched again around those endpoints, less broadly in the direction we already searched, and more broadly in the direction we hadn't. Then, we searched close to those endpoints and determined that going any further would not optimize the model. This is how we arrived at our hyperparameters. They ended up being:
n_estimators = 150
learning_rate = .06125
max_depth = 4
min_samples_leaf = 150

The final MSE turned out to be 2.548

## Model Predictive Capabilities
Overall, it seems that, in the very least for the Gradient Boosting and Linear Model, predictions are relatively capable given the task and the range of the input. What's most lacking is further study into the nature of the data from an interpretive standpoint, for the purpose of policy and social decisions concerning AI usage in schools. This, however, can be ameliorated with more study.