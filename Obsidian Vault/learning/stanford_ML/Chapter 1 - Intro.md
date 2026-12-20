## 1.1: A motivating example
- *learning*:
	- the process by which the correct parameter settings are developed to return the correct answer from the model 
- Training process:
	1. Start off with a randomly initialized model that has yet no function
	2. Input data set 
	3. Tweak the knobs to make the model perform better or worse, based off of the examples 
	4. Repeat 2 and 3 until the model returns the correct predictions

## 1.2: Key Components 
- **Most Important Components of Machine Learning:**
	1. the *data* that we can learn from
	2. a *model* of how to transform the data 
		a model is made up of a **fixed set** of *parameters* 
	3. an *objective function* that quantifies how well (or badly) the model is doing
	4. an *algorithm* to **adjust the model's parameters** to optimize the objective function 
- [1.2.1] **Data** 
	- *examples* - a data point, data instance, or a sample 
		- *examples* are made up of a set of attributes called *features*, which how models **make predictions** 
		- in *supervised learning*, the model is trying to find **the value** of a special attribute called the *label or target*, which is **not part** of the model's input 
		- when every *example* is characterized by the same number of features, the **inputs** are called *fixed-length vectors* , with that constant length called the *dimensionality* of the data
- [1.2.2] **Models** 
	- the computational machinery for **ingesting data** of one type, and **spitting out predictions** of a possibly different type
- [1.2.3] **Objective Functions** - How to gauge how the model is improving?
	- *objective functions* are a formal measure of how the model is performing
	- defined so that **lower is better**; this is why they are sometimes called *loss functions* 
		- the most common loss function is *squared error*, or the square of the difference between the **prediction and the ground truth target** 
	- thus, the most common objective of machine learning is to **minimize the error rate** , or the **fraction of examples that our predictions disagree with the ground truth** 
		- objectives like *error rate* are more difficult to optimize; sometimes its better to optimize a *surrogate objective* 
	- **Optimization:**
		- think of the *loss* as a **function of the model's parameters** ( f(x) ) and the *training dataset* as a **constant** ( + C ); the best values of the model's parameters are found by **minimizing the loss** gathered from the training samples, or the objective function 
		- **What if the training data doesn't accurately calibrate the model?:**
			we separate the data into two types: 
			1. *Training dataset* - for learning model parameters
			2. *Test dataset* - for evaluation 
		- *Overfitting*: when the model performs well on the training set, but **fails to generalize to unseen data** 
- [1.2.4] **Optimization Algorithms** 
	- once you have your four components, you need an *algorithm* to findf the best parameters to minimize the loss function
		- *gradient descent* - based on how much the loss reacts when changing the parameters by a small amount, this algorithm updates the parameter **in the direction that lowers the loss** (the opposite direction, in this case)

## 1.3: Kinds of Machine Learning Problems 
- [1.3.1] **Supervised Learning** 
	- a dataset with both **features and labels is given** 
	- the model will **predict the label** when given input features 
	- each **feature-label** pair is called an *example* 
		- can also refer to a collection of inputs 
	- 