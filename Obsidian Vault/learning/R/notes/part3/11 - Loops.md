## 11.1: Expected Values 
- The *expected value* of a random event is a **type of weighted average**; it is the **sum of each possible outcome of the event**, weighted by the probability that each outcome occurs:![[Pasted image 20261219124054.png]]
	- example using dice:![[Pasted image 20261219124220.png]]- the *expected value* will **equal the average** if every outcome has the **same chance of occurring** 

## 11.2: expand.grid 
- a way to write out **every combination** of the elements in *n* vectors 
- `rolls <- expand.grid(die, die)` stores the list of element combinations in [rolls] 
	- can be used with as many vectors as you want 
- you can determine the **value of each roll** once you’ve made your list of outcomes. This will be the **sum of the two dice**, which you can calculate using R’s element-wise execution:
- ```
  rolls$value <- rolls&Var1 + rolls$Var2
  head(rolls, 3) 
  ```