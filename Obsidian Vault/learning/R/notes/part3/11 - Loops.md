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
	
	## Var1 Var2 value
	## 1    1    3 
	## 2    1    3 
	## 3    1    4 
	
	note: 
	$ pulls out a single column from a data frame by name
	head() shows you the first few rows (in this case, 3) 
	c() [concatenate] takes several values and puts them together into one vector
	```


## 11.3: for Loops 
```
for (value in that) {
	this
}
```
- where `that` is an object that holds a **set of objects** :
```
for (value in c("My", "first", "for", "loop")) {
	print("one run")
}
```
- The for loop will create an object named `value` and assign it a new value on each run of the loop (value can also be whatever you want)
	- for loops **DO NOT RETURN OUTPUT** - you must make an object before, and save values during the loop:
```
chars <- vector(length = 4)  ## empty vector of length 4 

words <- c("I", "have", "four", "words")

for (i in 1:4) {
	chars[i] <- words[i]
}
```

## 11.4: while Loops
- runs while a `condition` remains **TRUE**:
```
while (condition) {
	code
}
```
- best used when looping things that takes a varying number of iterations, maybe like calculating how long it takes to go broke playing slots (LOL!)

## 11.5: repeat Loops 
- runs until you tell it to stop (by hitting Escape) or until they encounter the command `break`
```
plays_till_broke <- function(start_with) {
	cash <- start_with
	n <- 0 
	repeat {
		cash <- cash - 1 + play() 
		n <- n + 1 
		if (cash <= 0) {
		break
		}
	}
	n
}
```