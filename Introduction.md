### What is Machine Learning?
Machine Learning is an application of Artificial Intelligence that enables systems to learn from vast volumes of data and solve specific problems. 
It uses computer algorithms that improve their efficiency automatically through experience.

### So what is Artificial Intelligence?
 - The ability of a digital computer or computer-controlled robot to perform tasks commonly associated with intelligent beings.

 - The theory and development of computer systems able to perform tasks normally requiring human intelligence, such as visual perception, speech recognition, decision-making, and translation between languages.


There are primarily three types of machine learning: 


**1. Supervised**

Supervised learning uses labeled data to train machine learning models. In labeled data, the output is already known. The model just needs to map the inputs to the respective outputs. 

An example of supervised learning is to train a system that identifies the image of an animal. 

Some of the most popularly used supervised learning algorithms are:

* Linear Regression 
* Logistic Regression 
* Support Vector Machine
* K Nearest Neighbor 
* Decision Tree
* Random Forest
* Naive Bayes




**2. Unsupervised**

Unsupervised learning uses unlabeled data to train machines. Unlabeled data doesn’t have a fixed output variable. The model learns from the data, discovers the patterns and features in the data, and returns the output.

Some of the common examples of unsupervised learning are:

* K Means Clusterin
* Hierarchical Clustering 
* DBSCAN 
* Principal Component Analysis




**3. Reinforcement Learning**

Reinforcement Learning trains a machine to take suitable actions and maximize its rewards in a particular situation. It uses an agent and an environment to produce actions and rewards. The agent has a start and an end state. But, there might be different paths for reaching the end state, like a maze. In this learning technique, there is no predefined target variable. 

An example of reinforcement learning is to train a machine that can identify the shape of an object, given a list of different objects. In the example shown, the model tries to predict the shape of the object, which is a square in this case.

Some of the important reinforcement learning algorithms are:

* Q-learning 
* Sarsa 
* Monte Carlo 
* Deep Q network


Machine Learning and Deep Learning both offer ways to train models and classify data


### What is Deep Learning?
Deep learning is a branch of machine learning that teaches computers to do what comes naturally to humans: **learn from experience.** 
Deep learning uses **neural networks** to learn useful representations of features directly from data. 
Deep learning models can achieve state-of-the-art accuracy in object classification, sometimes exceeding human-level performance.

Neural networks combine multiple nonlinear processing layers, using simple elements operating in parallel and inspired by biological nervous systems. 



### What is a Neural Network?

Neural networks reflect the behavior of the human brain, allowing computer programs to recognize patterns and solve common problems in the fields of AI, machine learning, and deep learning.

Neural networks, also known as artificial neural networks (ANNs) or simulated neural networks (SNNs) are comprised of node layers, containing:

1. An input layer
2. One or more hidden layers
3. An output layer. 

Each node, or artificial neuron, connects to another and has an associated weight and threshold. 

If the output of any individual node is above the specified threshold value, that node is activated, sending data to the next layer of the network. Otherwise, no data is passed along to the next layer of the network.

The **deep** in deep learning is just referring to the depth of layers in a neural network. 

A neural network that consists of more than three layers—which would be inclusive of the inputs and the output—can be considered a deep learning algorithm. 

A neural network that only has two or three layers is just a basic neural network.

![](https://github.com/ryan-cushnahan/neural-networks-deep-learning/blob/main/images/deep_neural_network.png)


### How do Neural Networks work?

Think of each individual node as its own **linear regression** model, composed of input data, weights, a bias (or threshold), and an output.

### First of all, what is Regression?

Regression analysis is a form of predictive modelling technique that investigates the relationship between X and Y, where X is the independent variable Y is the dependent variable.

### Types of Regression

There are two types of Regression. 

1. **Linear Regression** used with continuous variables.

2. **Logistic Regression** used with categorical variables.

### What is Linear Regression?

Linear regression analysis is used to predict the value of a variable based on the value of another variable. 

The variable you want to predict is called the **dependent variable**. 

The variable you are using to predict the other variable's value is called the **independent variable**.

This form of analysis estimates the coefficients of the linear equation, involving one or more independent variables that best predict the value of the dependent variable. 

Linear regression fits a straight line or surface that minimizes the discrepancies between predicted and actual output values. 

There are simple linear regression calculators that use a “least squares” method to discover the best-fit line for a set of paired data. 

You then estimate the value of Y (dependent variable) from X (independent variable).

Linear-regression models are relatively simple and provide an easy-to-interpret mathematical formula that can generate predictions.

A linear regression line has an equation of the form **Y = mX + c** 


![Equation of a straight line](https://github.com/ryan-cushnahan/neural-networks-deep-learning/blob/main/images/y_equals_mx_plus_c.png)

**Y** is the dependent variable

**X** is the independent variable

**m** is the slope of the line

**c** is the intercept (the value of y when x = 0).

**Least-Squares Regression**

The most common method for fitting a regression line is the method of least-squares. This method calculates the best-fitting line for the observed data by minimizing the sum of the squares of the vertical deviations from each data point to the line (if a point lies on the fitted line exactly, then its vertical deviation is 0). Because the deviations are first squared, then summed, there are no cancellations between positive and negative values.

So basically Linear Regression is a commonly used supervised Machine Learning algorithm that predicts continuous values. It assumes that there is a linear relationship present between dependent and independent variables. In simple words, it finds the best fitting line/plane that describes two or more variables. 

On the other hand, **Logistic Regression ** is another supervised Machine Learning algorithm that helps fundamentally in binary classification (separating discreet values).


### What is Logistic Regression?

Logistic regression is an example of supervised learning. It is used to calculate or predict the probability of a binary (yes/no) event occurring.

Although the usage of Linear Regression and Logistic Regression algorithm is completely different, mathematically we can observe that with an additional step we can convert Linear Regression into Logistic Regression.
