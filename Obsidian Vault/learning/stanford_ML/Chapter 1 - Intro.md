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
		- when every *example* is characterized by the same number of 