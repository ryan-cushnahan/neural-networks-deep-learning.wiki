**Logistic Regression as a Neural Network**

Logistic Regression is a learning algorithm to use when the output labels Y are all either **zero** or **one**

The paramaters of logistic regression are:

* X - X dimensional vector which represents an image
* W - Vector of coefficients (Weights or slopes)
* b - bias (Or intercept term)
* y hat - the predicted probability of the output variable being equal to 1


The values of W are learned during the training process of the logistic regression model and are used to make predictions on new data.

The logistic regression model calculates the weighted sum of the input variables (i.e., Wx + b), where W is the vector of coefficients and b is the intercept term, and applies the logistic function to this sum to obtain the predicted probability of the outcome variable being equal to 1.

Mathematically, the predicted probability ŷ can be written as:

ŷ = P(y=1|x) = 1 / (1 + exp(- (Wx + b)))

where exp() is the exponential function.

Note that ŷ is a continuous value between 0 and 1, and it represents the probability of the output variable being equal to 1 for a given set of input variables. To make a binary classification decision, a threshold probability (e.g., 0.5) is typically chosen, and if the predicted probability ŷ is greater than or equal to the threshold, the output is classified as 1; otherwise, it is classified as 0.

